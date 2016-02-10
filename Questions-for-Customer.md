##### Associating Sections and Instructors
Currently OSU Course Catalog exposes an instructor fields with values such as `O Hara, L.`. We currently do not have a way of associating this value and the email of instructors.

##### If the section exists, but not for this term (needs terms_sections record)
In this case, we are overwriting the values of `current_enrollment` and `max_enrollment` for the current term.
