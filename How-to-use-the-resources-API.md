![T3 Innovation Network Logo](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609273002/t3-desm/T3Logo_lv3xpn.png)

# Description
All the resources in the DESM tool can be accessed as JSON-LD through the `resources api`. The following root endpoints are available to use:

## Abstract Class Sets
- `/resources/abstract-class-sets`

**Example response**
```
[
  {
      "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
      "concepts": [
          "https://desmsolutions.org/resources/abstract-classes/Current+Student",
          "https://desmsolutions.org/resources/abstract-classes/Non-Citizen",
          "https://desmsolutions.org/resources/abstract-classes/Non-Member",
          "https://desmsolutions.org/resources/abstract-classes/Full-Time"
      ]
  }
]
```

## Specific Abstract Class Set
`/resources/abstract-class-sets/Audience`

**Example response**

```
{
  "name": "Audience",
  "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
  "source_uri": "https://purl.org/ctdl/terms/Audience",
  "description": "If the resource is applicable or available for any type of audience, do not select anything.",
  "created_at": "2022-02-24T16:56:16.136Z",
  "concepts": [
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Current+Student",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/CurrentStudent",
          "pref_label": "Current Student",
          "definition": "Student currently participating in a learning opportunity."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Non-Citizen",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/NonCitizen",
          "pref_label": "Non-Citizen",
          "definition": "Person who is not a legally recognized subject of a particular nation, state, province, or commonwealth."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Non-Member",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/NonMember",
          "pref_label": "Non-Member",
          "definition": "Individual without membership status or privileges conferred by an organization, society, or recognized group."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Full-Time",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FullTime",
          "pref_label": "Full-Time",
          "definition": "Participation in a learning opportunity to an extent that meets the opportunity's requirements for full-time status."
      }
  ]
}
```
## Specific Abstract Class
`/resources/abstract-classes/Citizen`

**Example response**
```
{
  "uri": "https://desmsolutions.org/resources/abstract-classes/Citizen",
  "source_uri": "https://purl.org/ctdl/vocabs/audience/Citizen",
  "pref_label": "Citizen",
  "definition": "Person who is a legally recognized subject of a particular nation, state, province, or commonwealth.",
  "spine": "https://desmsolutions.org/resources/specifications/Spec+2"
}
```

## Configuration Profiles List
`/resources/configuration-profiles`

**Example response**
```
[
    "https://desmsolutions.org/resources/configuration-profiles/Test+Configuration+Profile"
]
```

## Specific Configuration Profile
`/resources/configuration-profiles/Test+Configuration+Profile`

**Example Response**
```
{
  "name": "Medical",
  "createdAt": "12-18-2020",
  "updatedAt": "12-18-2020",
  "description": "This configuration profile is meant to hold mapping of specification related to the education area, with domains like student, organization, grade, etc.",
  "abstractClasses": {...},
  "mappingPredicates": {...},
  "profileAdministrator": {...},
  "standardsOrganizations": [...]
}
```