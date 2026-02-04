## Sort list of objects by key
`echo '{"nodes":[{"id":"B"}, {"id": "A"}]}' | jq '.nodes=(.nodes | sort_by(.id))'`
```json
{
  "nodes": [
    {
      "id": "A"
    },
    {
      "id": "B"
    }
  ]
}
```