![ERD Model for Membership Extras Extension](https://user-images.githubusercontent.com/21999940/69163642-7a5ea400-0ae6-11ea-9b6c-8c9a88253df3.png)

## Notes
1. We're using civicrm_line_item to store both line items for contributions (default civicrm behaviour) and line items for payment plans (ie. recurring contributions). 
1. The relationship between recurring contributions and line items is a many to many relationship implemented via membership_extras_subscription_line table. On it, we're keeping start and end dates for each line too, plus if the line is auto-renewable.
1. The civicrm_value_payment_plan_periods table is a custom group with two custom fields we use to link successive payment plans. This is used on payment plans with multiple installments, on auto-renewal job, so that only payment plans without a "next_period" set are renewed. 