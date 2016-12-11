## Usage
Used for backups storage (S3/Glacier only).

## Access
Go to <https://openmrs.signin.aws.amazon.com/console> to access AWS Console. 

Several different users have full admin access:
  - Burke
  - Chagara
  - Cintia
  - Pascal
  - Paul (also has access to the root account)

Every admin should have MFA enabled on their account.


## Creating resources
AWS infra should be totally maintaned by [cloudformation](../tree/master/cloudformation)
(no changes should be done manually on AWS console).

Details about backups can be found in [Backups strategy](Backups-Strategy)
document.

## Support
AWS support is available inside AWS console. 
