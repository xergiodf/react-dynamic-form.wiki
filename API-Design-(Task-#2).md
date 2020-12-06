## Requirement 
- One Form per line of coverage
  - Workers compensation
  - Cyber insurance
  - Farm insurance
- Fields could or not be reusable

## Approach
 Given the [current API](https://gist.githubusercontent.com/anthonyshort/611848c557f11a5eb021dcfda6ef8989/raw/8ab4939db61cede0f3f7c08f7f3b27c68e973dd4/questions.json) we can understand that:
- There's a relational model between Questions and Applications of `many-to-many`.
- Questions belongs to a Section (Steps of the form).
- There's an order for presenting Questions inside a Section.
- A Question can be dependent of other Question (and triggered by a specific value).

Considering the previous analysis, and the relational nature of the origin of data, the team propose to build a Backend for Frontend API. This API can be either a GraphQL or REST API. An active form would be requested based type of form, with the associated Sections and Questions.

### Entities
- Form
  - id: ID!
  - type: WorkCompensation|CyberInsurance|FarmInsurance
  - sections: [Section]
- Section
  - id: ID!
  - type: string
  - order: number
  - title: string
  - subtitle: string
  - questions: [Question]
- Question
  - id: ID!
  - type: text|textarea|checkbox|radio|email|phone|number
  - apiName: string
  - label: string
  - order: number
  - placeholder: string
  - hint: string
  - required: boolean
  - repeatable: boolean
  - options: [Option]
  - depends: [Option]
- Option
  - key: string
  - value: string

## JSON Example
```json
{

}
```