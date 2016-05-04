Category List
Description: Returns full category list ordered by weight

Endpoint: https://allstars-belatrix.herokuapp.com:443/api/category/list/

Request: GET

Formats supported: JSON

Params:
pk: Number 
name: String
weight: Number

project_id - {Integer} The associated project ID (Required)
suite_id - {Integer} The associated suite ID (Required)
page - {Integer} of the page (Default: 1)
Response
{
  "pagination": { .... },
  "steps": [
    { 
      ....,
      "custom_fields": [
        { .... },
        { .... }
      ]
    },
    { 
      ....,
      "custom_fields": [
        { .... },
        { .... }
      ]
    }
  ]
}
Example ruby request
HTTParty.get('https://example.api.testlodge.com/v1/projects/1/suites/1/steps.json')
Example Response
Response code: 200

{
  "pagination": { 
    "total_entries":2,
    "total_pages":1,
    "current_page":1,
    "next_page":null,
    "previous_page":null,
    "per_page":10 
  },
  "steps":[{
    "id":1,
    "step_number":"TC01",
    "title":"step title",
    "description":"Sample body content",
    "test_steps":"1: step one. 2: step two",
    "expected_result":"Does something"
    "project_id":1,
    "last_saved_by_id":2,
    "custom_fields": [{
      "id":1,
      "name":"Further details",
      "value":"Some further details that should be included"
    }],
    "created_at":"2014-02-26T14:33:58Z",
    "updated_at":"2014-02-26T14:33:58Z"
  },
  { .... }]
}
 
