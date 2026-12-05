# PROG101 Final Project --- Group D

## Pseudocode

The pseudocode below is transcribed and formatted from the group's
project report.

``` text
FUNCTION IsValidBatch(materialCode : STRING, weightKg : REAL, actionType : STRING) : BOOLEAN
    IF (materialCode = "PLS" OR materialCode = "MTL" OR materialCode = "PPR" OR materialCode = "ORG")
       AND weightKg > 0
       AND (actionType = "DROP" OR actionType = "PICKUP") THEN
        RETURN TRUE
    ELSE
        RETURN FALSE
    ENDIF
ENDFUNCTION


FUNCTION HasEnoughCapacity(weightKg : REAL, hubMaxCapacity : REAL, hubCurrentLoad : REAL) : BOOLEAN
    DECLARE availableSpace : REAL
    availableSpace <- hubMaxCapacity - hubCurrentLoad

    IF weightKg <= availableSpace THEN
        RETURN TRUE
    ELSE
        RETURN FALSE
    ENDIF
ENDFUNCTION


FUNCTION CalculateAverageWeight(totalApprovedWeight : REAL, approvedBatches : INTEGER) : REAL
    IF approvedBatches > 0 THEN
        RETURN totalApprovedWeight / approvedBatches
    ELSE
        RETURN 0.0
    ENDIF
ENDFUNCTION


ALGORITHM Main
    DECLARE materialCode, actionType, statusMessage, continueSession, choiceInput : STRING
    DECLARE weightKg, hubMaxCapacity, hubCurrentLoad, availableSpace : REAL
    DECLARE totalApprovedWeight, plasticWeight, metalWeight, otherWeight, avgWeight : REAL
    DECLARE approvedBatches, rejectedBatches : INTEGER

    hubMaxCapacity <- 500.0
    hubCurrentLoad <- 120.0
    totalApprovedWeight <- 0.0
    plasticWeight <- 0.0
    metalWeight <- 0.0
    otherWeight <- 0.0
    approvedBatches <- 0
    rejectedBatches <- 0
    continueSession <- "Y"

    WHILE continueSession = "Y" OR continueSession = "y" DO
        OUTPUT "Enter material code (PLS, MTL, PPR, ORG):"
        INPUT materialCode
        OUTPUT "Enter batch weight in kg:"
        INPUT weightKg
        OUTPUT "Enter action mode (DROP or PICKUP):"
        INPUT actionType

        IF IsValidBatch(materialCode, weightKg, actionType) = TRUE THEN
            availableSpace <- hubMaxCapacity - hubCurrentLoad

            IF HasEnoughCapacity(weightKg, hubMaxCapacity, hubCurrentLoad) = TRUE THEN
                hubCurrentLoad <- hubCurrentLoad + weightKg
                totalApprovedWeight <- totalApprovedWeight + weightKg
                approvedBatches <- approvedBatches + 1

                IF materialCode = "PLS" THEN
                    plasticWeight <- plasticWeight + weightKg
                ELSE
                    IF materialCode = "MTL" THEN
                        metalWeight <- metalWeight + weightKg
                    ELSE
                        otherWeight <- otherWeight + weightKg
                    ENDIF
                ENDIF

                statusMessage <- "ACCEPTED - Logged for hub (" + actionType + ")"
            ELSE
                rejectedBatches <- rejectedBatches + 1
                statusMessage <- "DEFERRED - Exceeds available capacity (" + availableSpace + " kg remaining)"
            ENDIF
        ELSE
            rejectedBatches <- rejectedBatches + 1
            statusMessage <- "INVALID INPUT - Verify material code, positive weight (>0), and mode"
        ENDIF

        OUTPUT statusMessage
        OUTPUT "Process another batch? (Y/N):"
        INPUT choiceInput
        continueSession <- choiceInput
    ENDWHILE

    avgWeight <- CalculateAverageWeight(totalApprovedWeight, approvedBatches)
    OUTPUT "=== SESSION SUMMARY ==="
    OUTPUT "Approved Batches: " + approvedBatches
    OUTPUT "Rejected/Deferred Batches: " + rejectedBatches
    OUTPUT "Total Approved Weight (kg): " + totalApprovedWeight
    OUTPUT "Plastic (kg): " + plasticWeight + " | Metal (kg): " + metalWeight + " | Other (kg): " + otherWeight
    OUTPUT "Average Approved Batch Weight (kg): " + avgWeight
ENDALGORITHM
```

**Note:** The report's pseudocode groups paper/cardboard (`PPR`) and
organic (`ORG`) under `otherWeight`, while plastic and metal have
separate totals. This file preserves that logic from the report.
