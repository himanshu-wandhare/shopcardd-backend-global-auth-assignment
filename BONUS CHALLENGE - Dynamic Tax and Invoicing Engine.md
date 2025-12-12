# Dynamic Tax & Invoicing Engine - Complete Design

## 1. The Logic Flow (Algorithm)

### Pseudocode for Tax Calculation

```
FUNCTION calculateTax(transaction):
    // Input validation
    IF transaction is NULL OR missing required fields:
        THROW ValidationError

    // Extract transaction details
    sellerState = transaction.seller.state
    buyerState = transaction.buyer.state
    itemType = transaction.item.type  // 'PRODUCT' or 'SERVICE'
    itemCategory = transaction.item.category
    baseAmount = transaction.amount

    // Step 1: Determine if transaction is intra-state or inter-state
    isIntraState = (sellerState == buyerState)

    // Step 2: Get applicable tax rate
    IF itemType == 'SERVICE':
        taxRate = getTaxRateFromMaster('SERVICE', itemCategory, transaction.date)
        // Default 18% for most services
    ELSE IF itemType == 'PRODUCT':
        taxRate = getTaxRateFromMaster('PRODUCT', itemCategory, transaction.date)
        // Could be 5%, 12%, 18%, or 28%
    ELSE:
        THROW InvalidItemTypeError

    // Step 3: Calculate tax components based on location
    IF isIntraState:
        cgstRate = taxRate / 2
        sgstRate = taxRate / 2
        igstRate = 0

        cgstAmount = (baseAmount * cgstRate) / 100
        sgstAmount = (baseAmount * sgstRate) / 100
        igstAmount = 0

        taxBreakdown = {
            type: 'INTRA_STATE',
            cgst: { rate: cgstRate, amount: cgstAmount },
            sgst: { rate: sgstRate, amount: sgstAmount },
            igst: { rate: 0, amount: 0 }
        }
    ELSE:
        cgstRate = 0
        sgstRate = 0
        igstRate = taxRate

        cgstAmount = 0
        sgstAmount = 0
        igstAmount = (baseAmount * igstRate) / 100

        taxBreakdown = {
            type: 'INTER_STATE',
            cgst: { rate: 0, amount: 0 },
            sgst: { rate: 0, amount: 0 },
            igst: { rate: igstRate, amount: igstAmount }
        }

    // Step 4: Calculate totals
    totalTaxAmount = cgstAmount + sgstAmount + igstAmount
    totalAmount = baseAmount + totalTaxAmount

    // Step 5: Return complete tax calculation
    RETURN {
        baseAmount: baseAmount,
        taxBreakdown: taxBreakdown,
        totalTaxAmount: totalTaxAmount,
        totalAmount: totalAmount,
        taxMasterId: taxRate.masterId,  // Reference to tax rule used
        calculatedAt: currentTimestamp
    }
END FUNCTION

FUNCTION getTaxRateFromMaster(itemType, category, effectiveDate):
    // Query Tax_Master table for applicable rate
    query = "
        SELECT id, tax_rate, cgst_rate, sgst_rate, igst_rate
        FROM Tax_Master
        WHERE item_type = :itemType
        AND category = :category
        AND effective_from <= :effectiveDate
        AND (effective_to IS NULL OR effective_to >= :effectiveDate)
        AND is_active = true
        ORDER BY effective_from DESC
        LIMIT 1
    "

    result = executeQuery(query, {itemType, category, effectiveDate})

    IF result is empty:
        // Fallback to default rates
        RETURN getDefaultTaxRate(itemType)

    RETURN result
END FUNCTION
```

### Flowchart Description

## ![alt text](/images/flowchart.drawio.png)

## 2. Database Design for Invoices

### Schema Design

![alt text](images/invoices_db_design.png)

```sql
-- =============================================
-- Tax Master Table
-- Stores all tax rates with validity periods
-- =============================================
CREATE TABLE Tax_Master (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    item_type ENUM('PRODUCT', 'SERVICE') NOT NULL,
    category VARCHAR(100) NOT NULL,
    hsn_sac_code VARCHAR(20),  -- HSN for products, SAC for services

    -- Tax rates (stored as percentages)
    tax_rate DECIMAL(5,2) NOT NULL,  -- Total tax rate (e.g., 18.00)
    cgst_rate DECIMAL(5,2),           -- Half of tax_rate for intra-state
    sgst_rate DECIMAL(5,2),           -- Half of tax_rate for intra-state
    igst_rate DECIMAL(5,2),           -- Full rate for inter-state

    -- Validity period
    effective_from DATE NOT NULL,
    effective_to DATE,

    -- Metadata
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    INDEX idx_item_type_category (item_type, category),
    INDEX idx_effective_dates (effective_from, effective_to),
    INDEX idx_hsn_sac (hsn_sac_code)
);

-- =============================================
-- Invoice Table
-- Master invoice record
-- =============================================
CREATE TABLE Invoice (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    invoice_date DATETIME NOT NULL,

    -- Transaction type
    transaction_type ENUM('PRODUCT_SALE', 'SERVICE_SALE') NOT NULL,
    platform_type ENUM('SHOPCARDD', 'CLEANING_SERVICE', 'HOTEL', 'RENTAL') NOT NULL,

    -- Seller information
    seller_id BIGINT NOT NULL,
    seller_name VARCHAR(255) NOT NULL,
    seller_gstin VARCHAR(15),
    seller_address TEXT,
    seller_state VARCHAR(100) NOT NULL,
    seller_state_code VARCHAR(2) NOT NULL,

    -- Buyer information
    buyer_id BIGINT NOT NULL,
    buyer_name VARCHAR(255) NOT NULL,
    buyer_gstin VARCHAR(15),
    buyer_address TEXT,
    buyer_state VARCHAR(100) NOT NULL,
    buyer_state_code VARCHAR(2) NOT NULL,

    -- Transaction classification
    is_intra_state BOOLEAN NOT NULL,  -- TRUE if same state, FALSE if different

    -- Amounts (stored in smallest currency unit, e.g., paise)
    subtotal_amount BIGINT NOT NULL,      -- Sum of all items before tax
    total_cgst_amount BIGINT DEFAULT 0,   -- Total CGST
    total_sgst_amount BIGINT DEFAULT 0,   -- Total SGST
    total_igst_amount BIGINT DEFAULT 0,   -- Total IGST
    total_tax_amount BIGINT NOT NULL,     -- Sum of all taxes
    discount_amount BIGINT DEFAULT 0,
    grand_total BIGINT NOT NULL,          -- Final amount

    -- Payment information
    payment_status ENUM('PENDING', 'PAID', 'PARTIALLY_PAID', 'REFUNDED') DEFAULT 'PENDING',
    payment_method VARCHAR(50),

    -- Metadata
    notes TEXT,
    status ENUM('DRAFT', 'FINALIZED', 'CANCELLED') DEFAULT 'DRAFT',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    finalized_at TIMESTAMP,

    INDEX idx_invoice_number (invoice_number),
    INDEX idx_seller (seller_id),
    INDEX idx_buyer (buyer_id),
    INDEX idx_invoice_date (invoice_date),
    INDEX idx_status (status),

    FOREIGN KEY (seller_id) REFERENCES Users(id),
    FOREIGN KEY (buyer_id) REFERENCES Users(id)
);

-- =============================================
-- Invoice Items Table
-- Individual line items in an invoice
-- =============================================
CREATE TABLE Invoice_Items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_id BIGINT NOT NULL,

    -- Item details
    item_type ENUM('PRODUCT', 'SERVICE') NOT NULL,
    item_id BIGINT NOT NULL,  -- Reference to Product or Service table
    item_name VARCHAR(255) NOT NULL,
    item_description TEXT,
    hsn_sac_code VARCHAR(20),

    -- Quantity and pricing
    quantity DECIMAL(10,3) NOT NULL,
    unit_price BIGINT NOT NULL,        -- Price per unit (in paise)
    line_total BIGINT NOT NULL,        -- quantity * unit_price

    -- Tax snapshot (preserves exact tax calculation at time of invoice)
    tax_master_id BIGINT NOT NULL,     -- Reference to Tax_Master used
    applicable_tax_rate DECIMAL(5,2) NOT NULL,  -- Snapshot of total rate

    -- Tax breakdown
    cgst_rate DECIMAL(5,2) DEFAULT 0,
    cgst_amount BIGINT DEFAULT 0,
    sgst_rate DECIMAL(5,2) DEFAULT 0,
    sgst_amount BIGINT DEFAULT 0,
    igst_rate DECIMAL(5,2) DEFAULT 0,
    igst_amount BIGINT DEFAULT 0,

    total_tax_amount BIGINT NOT NULL,
    line_total_with_tax BIGINT NOT NULL,

    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_invoice (invoice_id),
    INDEX idx_item_type_id (item_type, item_id),

    FOREIGN KEY (invoice_id) REFERENCES Invoice(id) ON DELETE CASCADE,
    FOREIGN KEY (tax_master_id) REFERENCES Tax_Master(id)
);

-- =============================================
-- Invoice Number Sequence Table
-- Ensures unique sequential invoice numbers
-- =============================================
CREATE TABLE Invoice_Number_Sequence (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    year INT NOT NULL,
    month INT NOT NULL,
    sequence_number INT NOT NULL,
    prefix VARCHAR(20) DEFAULT 'INV',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE KEY unique_year_month_seq (year, month, sequence_number),
    INDEX idx_year_month (year, month)
);

-- =============================================
-- Tax Audit Trail
-- Tracks all tax calculations for compliance
-- =============================================
CREATE TABLE Tax_Audit_Trail (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    invoice_id BIGINT NOT NULL,
    invoice_item_id BIGINT,

    -- Tax calculation snapshot
    calculation_timestamp TIMESTAMP NOT NULL,
    tax_master_id BIGINT NOT NULL,
    tax_rule_description TEXT,

    -- Input parameters
    base_amount BIGINT NOT NULL,
    seller_state VARCHAR(100),
    buyer_state VARCHAR(100),
    is_intra_state BOOLEAN,

    -- Calculated values
    tax_breakdown JSON,  -- Complete breakdown as JSON

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_invoice (invoice_id),
    FOREIGN KEY (invoice_id) REFERENCES Invoice(id) ON DELETE CASCADE,
    FOREIGN KEY (tax_master_id) REFERENCES Tax_Master(id)
);
```

### Key Design Principles

1. **Historical Tax Rate Preservation**: Each `Invoice_Items` record stores a snapshot of the tax rates (`applicable_tax_rate`, `cgst_rate`, `sgst_rate`, `igst_rate`) and references the `tax_master_id` that was active at the time of invoice creation.

2. **Immutability**: Once an invoice is finalized, its tax amounts never change, even if tax rules are updated in `Tax_Master`.

3. **Temporal Validity**: `Tax_Master` uses `effective_from` and `effective_to` dates to manage tax rate changes over time.

4. **Audit Trail**: Separate `Tax_Audit_Trail` table maintains complete history of tax calculations for compliance and debugging.

---

## 3. Invoice Generation Strategy

### Algorithm for Unique Sequential Invoice Numbers

```
FUNCTION generateInvoiceNumber():
    maxRetries = 3
    retryCount = 0

    WHILE retryCount < maxRetries:
        TRY:
            // Start database transaction with row-level locking
            BEGIN TRANSACTION WITH ISOLATION LEVEL SERIALIZABLE

            // Get current year and month
            currentYear = getCurrentYear()  // e.g., 2025
            currentMonth = getCurrentMonth()  // e.g., 1 for January

            // Lock and get next sequence number
            query = "
                SELECT sequence_number
                FROM Invoice_Number_Sequence
                WHERE year = :year AND month = :month
                ORDER BY sequence_number DESC
                LIMIT 1
                FOR UPDATE  -- Row-level lock
            "

            result = executeQuery(query, {year: currentYear, month: currentMonth})

            IF result is empty:
                // First invoice of this month
                nextSequence = 1
            ELSE:
                nextSequence = result.sequence_number + 1

            // Insert new sequence record
            INSERT INTO Invoice_Number_Sequence
                (year, month, sequence_number, prefix)
            VALUES
                (:year, :month, :nextSequence, 'INV')

            // Format invoice number: INV-YYYY-MM-XXXX
            invoiceNumber = formatInvoiceNumber(currentYear, currentMonth, nextSequence)
            // Example: INV-2025-01-0001

            COMMIT TRANSACTION

            RETURN invoiceNumber

        CATCH DatabaseLockException:
            ROLLBACK TRANSACTION
            retryCount++

            IF retryCount < maxRetries:
                // Exponential backoff
                sleepMilliseconds = 100 * (2 ^ retryCount)
                SLEEP(sleepMilliseconds)
            ELSE:
                THROW InvoiceGenerationError("Failed to generate unique invoice number after retries")

        CATCH Exception as e:
            ROLLBACK TRANSACTION
            THROW e

END FUNCTION

FUNCTION formatInvoiceNumber(year, month, sequence):
    // Pad sequence with leading zeros (4 digits)
    paddedSequence = padLeft(sequence, 4, '0')
    paddedMonth = padLeft(month, 2, '0')

    RETURN "INV-" + year + "-" + paddedMonth + "-" + paddedSequence
    // Examples:
    // INV-2025-01-0001
    // INV-2025-01-0002
    // INV-2025-12-9999
END FUNCTION
```

### High-Load Handling Strategies

#### 1. Database-Level Strategies

```sql
-- Use optimistic locking with version control
ALTER TABLE Invoice ADD COLUMN version INT DEFAULT 1;

-- Use PostgreSQL sequences (if using PostgreSQL)
CREATE SEQUENCE invoice_seq_2025_01 START 1;

-- Get next value atomically
SELECT nextval('invoice_seq_2025_01');
```

#### 2. Application-Level Strategies

```
STRATEGY: Distributed Invoice Number Generation

// Use Redis for distributed locking
FUNCTION generateInvoiceNumberDistributed():
    lockKey = "invoice_lock:" + getCurrentYear() + ":" + getCurrentMonth()
    lockTimeout = 5000  // 5 seconds

    // Acquire distributed lock
    lockAcquired = redisClient.setNX(lockKey, serverInstanceId, lockTimeout)

    IF NOT lockAcquired:
        // Wait and retry
        RETURN retryWithBackoff()

    TRY:
        // Generate invoice number safely
        invoiceNumber = generateInvoiceNumberFromDB()

        RETURN invoiceNumber
    FINALLY:
        // Release lock
        redisClient.delete(lockKey)
END FUNCTION
```

#### 3. Pre-Generation Pool Strategy

```
STRATEGY: Invoice Number Pool (For Very High Load)

// Background job pre-generates invoice numbers
FUNCTION preallocateInvoiceNumbers():
    poolSize = 100
    currentPool = getAvailablePoolSize()

    IF currentPool < 20:  // Low threshold
        FOR i = 1 TO poolSize:
            invoiceNumber = generateAndReserveInvoiceNumber()

            INSERT INTO Invoice_Number_Pool
                (invoice_number, status, reserved_at)
            VALUES
                (invoiceNumber, 'AVAILABLE', NOW())
        END FOR
END FUNCTION

// When creating invoice, pick from pool
FUNCTION getInvoiceNumberFromPool():
    BEGIN TRANSACTION

    query = "
        SELECT invoice_number
        FROM Invoice_Number_Pool
        WHERE status = 'AVAILABLE'
        LIMIT 1
        FOR UPDATE SKIP LOCKED  -- Skip locked rows
    "

    result = executeQuery(query)

    IF result is empty:
        // Fallback to direct generation
        RETURN generateInvoiceNumber()

    UPDATE Invoice_Number_Pool
    SET status = 'USED', used_at = NOW()
    WHERE invoice_number = result.invoice_number

    COMMIT TRANSACTION

    RETURN result.invoice_number
END FUNCTION
```

### Invoice Number Format Options

```
Format Options:

1. Year-Month-Sequence:
   INV-2025-01-0001
   INV-2025-01-0002

2. Fiscal Year Based:
   INV-FY2425-0001  (April 2024 to March 2025)

3. Seller-Specific:
   INV-S1234-2025-0001  (Seller ID included)

4. Platform-Specific:
   SHOP-2025-0001  (ShopCardd)
   SRV-2025-0001   (Services)

5. Continuous Sequence:
   INV-0000000001
   INV-0000000002
   (Never resets, but can grow very large)
```

### Complete Invoice Creation Flow

```
FUNCTION createInvoice(transactionData):
    // Step 1: Validate input
    validateTransactionData(transactionData)

    // Step 2: Calculate taxes for all items
    taxCalculations = []
    FOR EACH item IN transactionData.items:
        taxCalc = calculateTax({
            seller: transactionData.seller,
            buyer: transactionData.buyer,
            item: item,
            amount: item.amount
        })
        taxCalculations.push(taxCalc)
    END FOR

    // Step 3: Generate unique invoice number
    invoiceNumber = generateInvoiceNumber()

    // Step 4: Create invoice record
    BEGIN TRANSACTION

    invoice = INSERT INTO Invoice (
        invoice_number,
        invoice_date,
        seller_id, buyer_id,
        seller_state, buyer_state,
        is_intra_state,
        subtotal_amount,
        total_tax_amount,
        grand_total,
        status
    ) VALUES (...)

    // Step 5: Create invoice items with tax snapshots
    FOR EACH (item, taxCalc) IN zip(transactionData.items, taxCalculations):
        INSERT INTO Invoice_Items (
            invoice_id,
            item_type, item_name,
            quantity, unit_price,
            tax_master_id,
            applicable_tax_rate,
            cgst_rate, cgst_amount,
            sgst_rate, sgst_amount,
            igst_rate, igst_amount,
            total_tax_amount
        ) VALUES (...)
    END FOR

    // Step 6: Create audit trail
    INSERT INTO Tax_Audit_Trail (
        invoice_id,
        tax_master_id,
        calculation_timestamp,
        tax_breakdown
    ) VALUES (...)

    COMMIT TRANSACTION

    RETURN invoice
END FUNCTION
```

---

## Summary

This design provides:

**Flexible Tax Calculation**: Handles both intra-state (CGST+SGST) and inter-state (IGST) scenarios  
**Historical Accuracy**: Tax rates are frozen at invoice creation time  
**Scalability**: Multiple strategies for high-load invoice number generation  
**Audit Compliance**: Complete trail of tax calculations  
**Future-Proof**: Tax rate changes don't affect old invoices  
**Uniqueness Guarantee**: No duplicate invoice numbers even under concurrent load

---

## Additional Considerations

### 1. Tax Rate Management

```sql
-- Example: Insert tax rates for different product categories
INSERT INTO Tax_Master (item_type, category, hsn_sac_code, tax_rate, cgst_rate, sgst_rate, igst_rate, effective_from, description)
VALUES
    ('PRODUCT', 'Electronics', '8517', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Mobile phones and accessories'),
    ('PRODUCT', 'Clothing', '6201', 12.00, 6.00, 6.00, 12.00, '2024-01-01', 'Men''s apparel'),
    ('PRODUCT', 'Food Items', '1905', 5.00, 2.50, 2.50, 5.00, '2024-01-01', 'Biscuits and bakery products'),
    ('SERVICE', 'Cleaning', '998811', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Cleaning services'),
    ('SERVICE', 'Hotel', '996311', 18.00, 9.00, 9.00, 18.00, '2024-01-01', 'Hotel accommodation');
```

### 2. Error Handling

```
FUNCTION handleTaxCalculationError(error, transaction):
    // Log error with full context
    logError({
        errorType: error.type,
        errorMessage: error.message,
        transaction: transaction,
        timestamp: NOW()
    })

    // Notify administrators for critical errors
    IF error.isCritical:
        sendAlert(administrators, error)

    // Return user-friendly error
    RETURN {
        success: false,
        error: "Unable to calculate tax. Please contact support.",
        errorCode: error.code
    }
END FUNCTION
```

### 3. Performance Optimization

```sql
-- Add composite indexes for common queries
CREATE INDEX idx_invoice_seller_date ON Invoice(seller_id, invoice_date DESC);
CREATE INDEX idx_invoice_buyer_date ON Invoice(buyer_id, invoice_date DESC);
CREATE INDEX idx_invoice_status_date ON Invoice(status, invoice_date DESC);

-- Partition large tables by date
ALTER TABLE Invoice
PARTITION BY RANGE (YEAR(invoice_date)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

### 4. Compliance and Reporting

```sql
-- GST Report Query Example
SELECT
    DATE_FORMAT(invoice_date, '%Y-%m') as month,
    is_intra_state,
    SUM(subtotal_amount) as total_taxable_value,
    SUM(total_cgst_amount) as total_cgst,
    SUM(total_sgst_amount) as total_sgst,
    SUM(total_igst_amount) as total_igst,
    COUNT(*) as invoice_count
FROM Invoice
WHERE status = 'FINALIZED'
    AND invoice_date BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY DATE_FORMAT(invoice_date, '%Y-%m'), is_intra_state
ORDER BY month, is_intra_state;
```

---
