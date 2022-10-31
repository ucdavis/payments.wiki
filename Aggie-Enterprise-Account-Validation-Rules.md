# Aggie Enterprise Validation

## GL Strings

1. Must pass AE API validation
2. Fund can't be one of 13U00,13U01,13U02
3. Fund must roll up to 1200C, 1300C, or 5000C
4. Natural Account must roll up to 41000D or 44000D (but can't be either of these values. it would be invalid in #1 even if I didn't specifically check)

## PPM Strings
1. Must pass AE API validation
2. Looking up by project number and task number, must find GL posting data
3. Looking up by project number and task number, must find GlPostingFundCode
4. Looking up by project number and task number GL Fund can't be one of 13U00,13U01,13U02
5. Looking up by project number and task number GL Fund must roll up to 1200C, 1300C, or 5000C
6. ExpenditureType (Natural Account) must roll up to 41000D or 44000D