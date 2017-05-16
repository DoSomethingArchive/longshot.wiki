The following details the tokens available for use in the body of emails in Longshot. Admins can edit emails at `/admin/emails`.

These are for both email bodies and subjects. Please also note that the tokens are case-sensitive.

**ALL EMAILS**

`:status_page:` - text reading "status page" that links to the status page <br>
`:faq_page:` - text reading "FAQ page" that links to the FAQ page <br>
`:home_page:` - the name of the scholarship, links to home page <br>
`:email:` - mailto link to the email address for the scholarship, the text is the email address <br>

**APPLICANT - WELCOME**

`:first_name:` - the first name provided by the applicant <br>
`:last_name:` - the last name provided by the applicant <br>

**APPLICANT - SUBMITTED**

no additional tokens <br>

**APPLICANT - REQUEST**

`rec_name` - the name of the person the applicant is asking for a recommendation <br>

**APPLICANT - RECEIVED**

`link` - raw link to the status page <br>

**APPLICANT - NOMINATION**

`nom_name` - name of the person nominated as filled in on the nomination form <br>
`rec_name` - name of the person who nominated the applicant, as filled in on the nomination form <br>
`application` - the word "Application" which links to the homepage <br>

**RECOMMENDER - REQUEST**

`link` - the link to the page to provide the recommendation, the text reads "Please provide a recommendation" <br>
`applicant_name` - the name of the applicant that is requesting the recommendation <br>

**RECOMMENDER - RECEIVED**

`nominate_them` - text reading "Nominate them" that links to the homepage <br>

**GROUP EMAILS**

`:first_name:` - first name, if available <br>
`:last_name:` - last name, if available <br>