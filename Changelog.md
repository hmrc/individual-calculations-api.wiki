## 21st June 2021
**:wrench: Adjusted Documentation for Endpoints**
  * Added new text to the **businessId** field description to account for the change from **selfEmploymentId** to **businessId**

## 12th May 2021
Removal of redundant fields from **Retrieve SA Tax Calculation Taxable Income** - `v1.0` and `v2.0` - **Released into Production**<br>
UK Securities do not return an ID or name, so have been removed.
```
      "ukSecurities": [
        {
          "ukSecuritiesAccountId": "000000000000001",
          "ukSecuritiesAccountName": "account name"
        }
      ]
```


## 19th April 2021
🎉 **`v1.0` endpoints released into Production** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)<br>
🎉 **`v2.0` endpoints released into Production** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)<br>

## 12th March 2021
:wrench: **Update to `v1.0` and `v2.0` endpoint - released to Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0) | [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
- Retrieve SA Tax Calculation Income Tax and NICs Calculated
```
The following fields now return decimals - due for production release in April
    "taxDeductedAtSource": {
      "savings": 12500.99,
      "ukLandAndProperty": 12500.99
    }
```

## 26th February 2021
🎉 **New API Version - `v2.0` endpoints available in Sandbox** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)<br>

*The following endpoints contain no changes:*
- List SA Tax Calculations<br>
- Trigger a SA Tax Calculation<br>
- Retrieve SA Tax Calculation Metadata<br>
- Retrieve SA Tax Calculation Messages<br>
- Intent to Crystallise<br>
- Crystallisation<br>

*The following endpoints have new objects and fields:*
- Retrieve SA Tax Calculation Taxable Income<br>
```
The following fields are new:
  "detail": {
    "payPensionsProfit": {
      "totalSeafarersDeduction":
      "totalForeignTaxOnForeignEmployment":
      "totalShareSchemesIncome":
      "totalOverseasPensionsStateBenefitsRoyalties":
      "totalAllOtherIncomeReceivedWhilstAbroad":
      "totalOverseasIncomeAndGains":
      "totalForeignBenefitsAndGifts":
    },
    "savingsAndGains": {
      "totalOfAllGains":
      "totalUkSavingsAndSecurities":
      "totalGainsWithNoTaxPaidAndVoidedIsa":
      "totalForeignGainsOnLifePoliciesNoTaxPaid":
      "totalForeignSavingsAndGainsIncome":
    },
    "dividends": {
      "totalUkDividends":
      "totalForeignDividends":
    },
    "gainsOnLifePolicies": {
      "totalUkGainsWithTaxPaid":
      "totalForeignGainsOnLifePoliciesWithTaxPaid":
    }
  }
```
- Retrieve SA Tax Calculation Income Tax and NICs Calculated<br>
```
The following fields and objects are new:
  "detail": {
    "incomeTax": {
      "giftAid": {
        "giftAidTaxReductions":
        "incomeTaxChargedAfterGiftAidTaxReductions":
        "giftAidCharge":
      }
    },
    "pensionSavingsTaxCharges": {
      "pensionSavingsTaxChargesDetail": {
        "excessOfLifetimeAllowance": {...}
        "pensionSchemeUnauthorisedPayments": {...}
      }
    },
    "nics": {
        "class2VoluntaryContributions":
      },
    "taxDeductedAtSource": {
      "specialWithholdingTaxOrUkTaxPaid":
    }
  }
```
- Retrieve SA Tax Calculation Allowances, Deductions and Reliefs<br>
```
The following objects are new and contain different fields and structure than found previously in v1.0:
    "reliefs": {
      "residentialFinanceCosts": {...}
      "foreignTaxCreditRelief": {...}
    }
```
- Retrieve SA Tax Calculation End Of Year Estimate<br>
```
The following objects are new:
  "detail": {
    "foreignCompanyDividends": {...},
    "eeaPropertyFhl": {...},
    "otherIncome": {...},
    "foreignPension": {...}
  }
```

## 24th February 2021
:wrench: **Updates to `v1.0` endpoints - released to Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)
- Retrieve SA Tax Calculation Taxable Income - *Internal updates only*<br>
- Retrieve SA Tax Calculation Income Tax and NICs Calculated - *Internal updates only*<br>
- Retrieve SA Tax Calculation Allowances, Deductions and Reliefs - *Removed fields (note: they will be available in `v2.0`)*<br>
```
The following items will no longer be returned after the next Production release in April 2021:
    "reliefs": {
       "residentialFinanceCosts": {...}, (removed)
       "foreignTaxCreditRelief": [...], (removed)
    }
```

🎉 **New `v1.0` endpoints - available in Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)
- Intent to Crystallise<br>
- Crystallisation


## 7th October 2020
:wrench: **Modified Retrieve self assessment tax calculation taxable income endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>

> detail.payPensionsProfit.`totalForeignPropertyProfit`<br>
detail.payPensionsProfit.`totalEeaFhlProfit`<br>
detail.payPensionsProfit.`totalEmploymentIncome`<br>

> detail.`totalOccupationalPensionIncome`<br>
detail.`totalStateBenefitsIncome`<br>
detail.`totalBenefitsInKind`<br>
detail.`totalPayeEmploymentAndLumpSumIncome`<br>
detail.`totalEmploymentExpenses`<br>

> detail.payPensionsProfit.businessProfitAndLoss.`eeaPropertyFhl` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`bsas` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`lossClaimsSummary` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`lossClaimsDetail` _object_<br>

> detail.payPensionsProfit.businessProfitAndLoss.`foreignProperty` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`bsas` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`lossClaimsSummary` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`lossClaimsDetail` _object_<br>

> detail.`savingsAndGains.ukSecurities` _object_<br>
detail.`lumpSums` _object_<br>
detail.`gainsOnLifePolicies` _object_<br>

:wrench: **Modified Retrieve self assessment tax calculation income tax NICs calculated endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>

> summary.incomeTax.`totalPensionSavingsTaxCharges`<br>
summary.incomeTax.`statePensionLumpSumCharges`<br>
summary.incomeTax.`incomeTaxDueAfterTaxReductions`<br>
summary.incomeTax.`totalIncomeTaxDue`<br>

> summary.`totalStudentLoansRepaymentAmount`<br>
summary.`totalAnnualPaymentsTaxCharged`<br>
summary.`totalRoyaltyPaymentsTaxCharged`<br>
summary.`totalTaxDeducted`<br>

> detail.incomeTax.`lumpSums` _object_<br>
detail.incomeTax.`gainsOnLifePolicies` _object_<br>
detail.`studentLoans` _object_<br>

> detail.pensionSavingsTaxCharges.`totalPensionCharges`<br>
detail.pensionSavingsTaxCharges.`totalTaxPaid`<br>
detail.pensionSavingsTaxCharges.`totalPensionChargesDue`<br>
> detail.pensionSavingsTaxCharges.`pensionSavingsTaxChargesDetail` _contains multiple objects_<br>

> detail.taxDeductedAtSource.`securities`<br>
detail.taxDeductedAtSource.`voidedIsa`<br>
detail.taxDeductedAtSource.`payeEmployments`<br>
detail.taxDeductedAtSource.`occupationalPensions`<br>
detail.taxDeductedAtSource.`stateBenefits`<br>

## 22nd September 2020
:wrench: **Modified Retrieve self assessment tax calculation end of year estimate endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields:<br>
> summary.`totalStudentLoansRepaymentAmount`<br>
summary.`totalAnnualPaymentsTaxCharged`<br>
summary.`totalRoyaltyPaymentsTaxCharged`<br>
summary.`totalTaxDeducted`<br>

> detail.otherDividends.`taxableIncome`<br>
detail.stateBenefits.`taxableIncome`<br>
detail.ukSecurities.`taxableIncome`<br>
detail.foreignProperty.`taxableIncome`<br>
detail.foreignProperty.`finalised`<br>
detail.foreignInterest.`taxableIncome`

:wrench: **Modified Retrieve self assessment tax calculation allowances, deductions and reliefs endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>
> detail.allowancesAndDeductions.`qualifyingLoanInterestFromInvestments`<br>
detail.allowancesAndDeductions.`postCessationTradeReceipts`<br>
detail.allowancesAndDeductions.`paymentsToTradeUnionsForDeathBenefits`<br>
detail.allowancesAndDeductions.`annualPayments` _object_<br>
detail.allowancesAndDeductions.`pensionContributions` _object_<br>

> detail.reliefs.`foreignTaxCreditRelief` _object_<br>
detail.reliefs.`reliefsClaimed` _object_<br>
detail.reliefs.`pensionContributionReliefs` _object_<br>

## 5th May 2020
:wrench: **Modified Retrieve self assessment tax calculation income tax NICs calculated endpoint** `v1.0` `Deployed to Production`<br>
New optional field:<br>
..detail.taxDeductedAtSource.`cis`<br>

## 5th May 2020
:wrench: **Modified Retrieve self assessment tax calculation taxable income endpoint** `v1.0` `Deployed to Production`<br>
New optional field :<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyNonFhl.lossClaimsSummary.`broughtForwardCarrySidewaysIncomeTaxLossesUsed`<br>

## 24th January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Taxable Income endpoint** `v1.0` `Deployed to Production`<br>
New optional 'Business Source Adjustable Summary' object within each business source:<br>
..businessProfitAndLoss.selfEmployments[].`bsas`<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyFhl.`bsas`<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyNonFhl.`bsas`<br>

## 22nd January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Taxable Income endpoint** `v1.0` `Deployed to Production`<br>
**New Fields:**<br>
..selfEmployments[].lossesSummary.`carrySidewaysIncomeTaxLossesUsed`<br>
..ukPropertyNonFhl.lossesSummary.`carrySidewaysIncomeTaxLossesUsed`<br>
**Removed Field:**<br>
..selfEmployments[].lossClaimsDetail.unclaimedLosses.`expires`

## 20th January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs endpoint** `v1.0` `Deployed to Production`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs fields
`summary.totalReliefs`, `detail.reliefs.residentialFinanceCosts.allowableAmount`, `detail.reliefs.residentialFinanceCosts.amountClaimed` and `detail.reliefs.residentialFinanceCosts.propertyFinanceRelief` now allow decimal places in response body

## 16th January 2020
:book: **Documentation improvements** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Taxable Income<br>
Field ...ukPropertyNonFhl.lossClaimsDetail.claimsNotApplied[].**claimType** updated to have correct enum values

## 13th January 2020
:book: **Documentation improvements** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs

## 16th December 2019
**🎉 Released v1.0 to Production** `v1.0` `Deployed to Production`

## 10th October 2019
**:wrench: Modified RULE_TAX_YEAR error** `v1.0` `Testable in Sandbox`
 * Error RULE_TAX_YEAR_EXCEEDED updated to RULE_TAX_YEAR_INVALID to better explain the scenario
 * Affected endpoints:
   * List Calculations
   * Trigger Calculation

## 15th November 2019
**📦Updates to endpoints:** `v1.0` `Documentation and Testable in Sandbox`
* Retrieve SA Tax Calculation Taxable Income - Business profit and loss field order changed (SE, UK Property FHL/Non-FHL)
* Retrieve SA Tax Calculation Taxable Income - Field descriptions adjusted for clarity
* Retrieve SA Tax Calculation Income Tax & Nics - New totalClass4LossesCarriedForward field added
* Retrieve SA Tax Calculation Income Tax & Nics - Class 4 NICs changed field order (readability clarity)
* Retrieve SA Tax Calculation Income Tax & Nics Calculated - Field descriptions adjusted for clarity

## 30th October 2019
**📦Updates to all endpoints** `v1.0` `Documentation and Testable in Sandbox`
 * Implemented HATEOAS links on responses from all endpoints

## 24th October 2019
:wrench: Updates to: `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Taxable Income - 'savings' array renamed to 'ukSavings'


## 10th October 2019
🎉**Endpoints released for testing** `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs
* Retrieve Self Assessment Tax Calculation End Of Year Estimate

:wrench: Updates to: `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Metadata - new field added
* Retrieve Self Assessment Tax Calculation Income Tax and NICs Calculated - restructured some fields
* Retrieve Self Assessment Tax Calculation Messages - documentation update


## 30th September 2019

🎉**Endpoints released for testing** `v1.0` `Documentation + Testable in Sandbox`
* Trigger a Self Assessment Tax Calculation
* List Self Assessment Tax Calculations
* Retrieve Self Assessment Tax Calculation Metadata
* Retrieve Self Assessment Tax Calculation Income Tax and NICs Calculated
* Retrieve Self Assessment Tax Calculation Taxable Income
* Retrieve Self Assessment Tax Calculation Messages

:book: **Endpoints documentation available in Sandbox** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs
* Retrieve Self Assessment Tax Calculation End Of Year Estimate