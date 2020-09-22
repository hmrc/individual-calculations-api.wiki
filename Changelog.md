## 22nd September 2020
:wrench: **Modified Retrieve self assessment tax calculation end of year estimate endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields:<br>
summary.`totalStudentLoansRepaymentAmount`<br>
summary.`totalAnnualPaymentsTaxCharged`<br>
summary.`totalRoyaltyPaymentsTaxCharged`<br>
summary.`totalTaxDeducted`<br>
detail.otherDividends.`taxableIncome`<br>
detail.stateBenefits.`taxableIncome`<br>
detail.ukSecurities.`taxableIncome`<br>
detail.foreignProperty.`taxableIncome`<br>
detail.foreignProperty.`finalised`<br>
detail.foreignInterest.`taxableIncome`

:wrench: **Modified Retrieve self assessment tax calculation allowances, deductions and reliefs endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields:<br>
detail.allowancesAndDeductions.`qualifyingLoanInterestFromInvestments`<br>
detail.allowancesAndDeductions.`postCessationTradeReceipts`<br>
detail.allowancesAndDeductions.`paymentsToTradeUnionsForDeathBenefits`<br>
detail.allowancesAndDeductions.annualPayments.`grossAnnualPayments`<br>
detail.allowancesAndDeductions.annualPayments.`reliefClaimed`<br>
detail.allowancesAndDeductions.annualPayments.`rate`<br>
detail.allowancesAndDeductions.pensionContributions.`totalPensionContributions`<br>
detail.allowancesAndDeductions.pensionContributions.`retirementAnnuityPayments`<br>
detail.allowancesAndDeductions.pensionContributions.`paymentToEmployersSchemeNoTaxRelief`<br>
detail.allowancesAndDeductions.pensionContributions.`overseasPensionSchemeContributions`<br>
detail.reliefs.foreignTaxCreditRelief[].`incomeSourceType`<br>
detail.reliefs.foreignTaxCreditRelief[].`incomeSourceId`<br>
detail.reliefs.foreignTaxCreditRelief[].`countryCode`<br>
detail.reliefs.foreignTaxCreditRelief[].`allowableAmount`<br>
detail.reliefs.foreignTaxCreditRelief[].`rate`<br>
detail.reliefs.foreignTaxCreditRelief[].`amountUsed`<br>
detail.reliefs.pensionContributionReliefs.`totalPensionContributionReliefs`<br>
detail.reliefs.pensionContributionReliefs.`regularPensionContributions`<br>
detail.reliefs.pensionContributionReliefs.`oneOffPensionContributionsPaid`<br>
detail.reliefs.reliefsClaimed[].`type`<br>
detail.reliefs.reliefsClaimed[].`amountClaimed`<br>
detail.reliefs.reliefsClaimed[].`allowableAmount`<br>
detail.reliefs.reliefsClaimed[].`amountUsed`<br>
detail.reliefs.reliefsClaimed[].`rate`<br>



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