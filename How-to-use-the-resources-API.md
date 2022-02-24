![T3 Innovation Network Logo](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609273002/t3-desm/T3Logo_lv3xpn.png)

# Description
All the resources in the DESM tool can be accessed as JSON-LD through the `resources api`. The following root endpoints are available to use:

## Abstract Class Sets
- `/resources/abstract-class-sets`

### Example response
```
[
  {
      "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
      "concepts": [
          "https://desmsolutions.org/resources/abstract-classes/Current+Student",
          "https://desmsolutions.org/resources/abstract-classes/Non-Citizen",
          "https://desmsolutions.org/resources/abstract-classes/Non-Member",
          "https://desmsolutions.org/resources/abstract-classes/Full-Time",
          "https://desmsolutions.org/resources/abstract-classes/Current+Military+Spouse",
          "https://desmsolutions.org/resources/abstract-classes/Public+Employee",
          "https://desmsolutions.org/resources/abstract-classes/Resident",
          "https://desmsolutions.org/resources/abstract-classes/Current+Military",
          "https://desmsolutions.org/resources/abstract-classes/Former+Military+%2F+Veteran",
          "https://desmsolutions.org/resources/abstract-classes/Private+Employee",
          "https://desmsolutions.org/resources/abstract-classes/Member",
          "https://desmsolutions.org/resources/abstract-classes/Current+Military+Dependent",
          "https://desmsolutions.org/resources/abstract-classes/Part-Time",
          "https://desmsolutions.org/resources/abstract-classes/Citizen",
          "https://desmsolutions.org/resources/abstract-classes/Former+Military+Spouse",
          "https://desmsolutions.org/resources/abstract-classes/Former+Student+%2F+Alumni",
          "https://desmsolutions.org/resources/abstract-classes/Non-Resident",
          "https://desmsolutions.org/resources/abstract-classes/Former+Military+Dependent",
          "https://desmsolutions.org/resources/abstract-classes/Person",
          "https://desmsolutions.org/resources/abstract-classes/Organization",
          "https://desmsolutions.org/resources/abstract-classes/Course",
          "https://desmsolutions.org/resources/abstract-classes/Credential",
          "https://desmsolutions.org/resources/abstract-classes/Employment",
          "https://desmsolutions.org/resources/abstract-classes/Competency",
          "https://desmsolutions.org/resources/abstract-classes/Program+of+Study",
          "https://desmsolutions.org/resources/abstract-classes/Earnings"
      ]
  }
]
```

## Specific Abstract Class Set
`/resources/abstract-class-sets/Audience`

### Example Response

```
{
  "name": "Audience",
  "uri": "https://desmsolutions.org/resources/abstract-class-sets/Audience",
  "source_uri": "https://purl.org/ctdl/terms/Audience",
  "description": "If the resource is applicable or available for any type of audience, do not select anything.",
  "created_at": "2022-02-24T16:56:16.136Z",
  "concepts": [
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Private+Employee",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/PrivateEmployee",
          "pref_label": "Private Employee",
          "definition": "Person employed in the private sector."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Current+Military",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/CurrentMilitary",
          "pref_label": "Current Military",
          "definition": "Current member of a nation's military."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Current+Military+Spouse",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/CurrentMilitarySpouse",
          "pref_label": "Current Military Spouse",
          "definition": "Spouse of a current member of a nation's military."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Full-Time",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FullTime",
          "pref_label": "Full-Time",
          "definition": "Participation in a learning opportunity to an extent that meets the opportunity's requirements for full-time status."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Current+Student",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/CurrentStudent",
          "pref_label": "Current Student",
          "definition": "Student currently participating in a learning opportunity."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Current+Military+Dependent",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/CurrentMilitaryDependent",
          "pref_label": "Current Military Dependent",
          "definition": "Dependent (usually a child) of a current member of a nation's military."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Former+Military+Dependent",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FormerMilitaryDependent",
          "pref_label": "Former Military Dependent",
          "definition": "Former dependent (usually a child) of a veteran of a nation's military."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Non-Resident",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/NonResident",
          "pref_label": "Non-Resident",
          "definition": "Person whose primary residence is not in nation, state, province, or commonwealth of concern."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Former+Military+%2F+Veteran",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FormerMilitary",
          "pref_label": "Former Military / Veteran",
          "definition": "Veteran of military service."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Citizen",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/Citizen",
          "pref_label": "Citizen",
          "definition": "Person who is a legally recognized subject of a particular nation, state, province, or commonwealth.",
          "spine": "https://desmsolutions.org/resources/specifications/SChema+file+2"
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Resident",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/Resident",
          "pref_label": "Resident",
          "definition": "Person whose permanent and principal home is in a particular nation, state, province, or commonwealth."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Member",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/Member",
          "pref_label": "Member",
          "definition": "Member of an organization, society, or recognized group."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Non-Member",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/NonMember",
          "pref_label": "Non-Member",
          "definition": "Individual without membership status or privileges conferred by an organization, society, or recognized group."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Public+Employee",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/PublicEmployee",
          "pref_label": "Public Employee",
          "definition": "Person employed in the public sector."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Former+Military+Spouse",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FormerMilitarySpouse",
          "pref_label": "Former Military Spouse",
          "definition": "Spouse of a veteran of a nation's military."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Non-Citizen",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/NonCitizen",
          "pref_label": "Non-Citizen",
          "definition": "Person who is not a legally recognized subject of a particular nation, state, province, or commonwealth."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Part-Time",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/PartTime",
          "pref_label": "Part-Time",
          "definition": "Participation in a learning opportunity to an extent that meets the opportunity's requirements for part-time status."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Former+Student+%2F+Alumni",
          "source_uri": "https://purl.org/ctdl/vocabs/audience/FormerStudent",
          "pref_label": "Former Student / Alumni",
          "definition": "Student who previously participated in a learning opportunity.",
          "spine": "https://desmsolutions.org/resources/specifications/SChema+file+1"
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Person",
          "source_uri": "http://desm.org/concepts/concepts/person",
          "pref_label": "Person",
          "definition": "A human being regarded as an individual."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Organization",
          "source_uri": "http://desm.org/concepts/organization",
          "pref_label": "Organization",
          "definition": "An organized body of people with a particular purpose."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Course",
          "source_uri": "http://desm.org/concepts/course",
          "pref_label": "Course",
          "definition": "A sequence of one or more educational events which aims to build knowledge, competence or ability of learners."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Credential",
          "source_uri": "http://desm.org/concepts/credential",
          "pref_label": "Credential",
          "definition": "A qualification, achievement, personal quality, or aspect of a person's background, typically when used to indicate that they are suitable for something."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Employment",
          "source_uri": "http://desm.org/concepts/employment",
          "pref_label": "Employment",
          "definition": "The condition of a person having paid work"
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Competency",
          "source_uri": "http://desm.org/concepts/competency",
          "pref_label": "Competency",
          "definition": "The ability of a person to do something successfully or efficiently."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Program+of+Study",
          "source_uri": "http://desm.org/concepts/programOfStudy",
          "pref_label": "Program of Study",
          "definition": "A program of study means any course or grouping of courses prerequisite to or indicative of a degree."
      },
      {
          "uri": "https://desmsolutions.org/resources/abstract-classes/Earnings",
          "source_uri": "http://desm.org/concepts/earnings",
          "pref_label": "Earnings",
          "definition": "Aggregate data on the earnings of persons."
      }
  ]
}
```
