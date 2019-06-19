# Get API key

1. 

# Call API

curl "http://<host>:<port>/api/projects/<project_id>/applications" -H "x-api-key:<API_KEY>" -H "x-api-version:1"
curl "http://<host>:<port>/api/projects/<project_id>/connections" -H "x-api-key:<API_KEY>" -H "x-api-version:1"
curl "http://<host>:<port>/api/projects/<project_id>/servers" -H "x-api-key:<API_KEY>" -H "x-api-version:1"
curl "http://<host>:<port>/api/projects/<project_id>/databases" -H "x-api-key:<API_KEY>" -H "x-api-version:1"

Host and port are the same as for web application