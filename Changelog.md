## 5th May 2020
:wrench: **Modified Retrieve self assessment tax calculation income tax NICs calculated endpoint** `v1.0` `Deployed to Production`<br>
New optional field :<br>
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