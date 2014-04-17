## User
  has_many devices
## Device
  has_one user
## Location
  * has_one device
  * has_one user

## Fence
## Group
  has_many devices
