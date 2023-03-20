# Get claim list
- endpint: `api/claim/list?status=`
- method: `GET`

**note**
- provide claim status you want to get as query string as follows
  - unHandled (default. can omit)
  - inProcess
  - done
  - archived

# Get claim detail
- endpint: `api/claim/:claimId/detail`
- method: `GET`

# Create claim
- endpint: `api/claim/create`
- method: `POST`

# Change claim status
- endpint: `api/claim/:claimId/changeStatus`
- method: `PUT`


# Set admins who are in charge of the claim
- endpint: `api/claim/assign`
- method: `PUT`

# Label
## Create label
## Update label
## Delete label


# Message
## Create message
- endpint: `api/claim/message/create`
- method: `POST`

## Update message
- endpint: `api/claim/message/update`
- method: `PUT`

