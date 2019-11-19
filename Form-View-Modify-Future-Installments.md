![View/Modify Future Installments Form](https://user-images.githubusercontent.com/21999940/69168947-71260500-0aef-11ea-8fb4-9c5d482a7e27.png)

## Notes
1. **Period Start Date**: corresponds to start date of recurring contribution (ie. the payment plan), and should match the receive date of the first contribution in the payment plan. Field: `civicrm_contribution_recur.start_date`.
1. **Period End Date**: corresponds to end date of recurring contribution. For payment plans with multiple installments, end date will be empty until the last contribution in the plan is completed. Plans with one installment or less will have this date filled in when it is renewed. Field: `civicrm_contribution_recur.start_date`.
1. **Line Start Date**: start date of that specific line item in payment plan. Field: `membershipextras_subscription_line.start_date`.
1. **Line End Date**: For all lines, will show largest end date of all line items in payment plan. Field: `MAX(membershipextras_subscription_line.end_date)`.
