## User
 * string username
 * string email
 * string name
 * has_many devices

## Device
 * string device_id
 * string name
 * string makemodel
 * has_one user

## Location
 * has_one device
 * has_one user

## Fence

## Group
  has_many devices
