![img_1229](https://cloud.githubusercontent.com/assets/2058205/12896012/7fdc5efe-ce54-11e5-9cb6-4c1f4f390eb9.JPG)
![img_3634](https://cloud.githubusercontent.com/assets/2058205/12896013/800bbd52-ce54-11e5-9d60-aae9cbfe8a30.JPG)
![img_4641](https://cloud.githubusercontent.com/assets/2058205/12896016/800eff26-ce54-11e5-988b-2589a61d3fd5.JPG)
![img_7093](https://cloud.githubusercontent.com/assets/2058205/12896014/800cfe56-ce54-11e5-8541-cbd18bad63cd.JPG)
![img_8588](https://cloud.githubusercontent.com/assets/2058205/12896015/800ebdf4-ce54-11e5-8df5-ac4abaf896f4.JPG)

```dot
digraph models_diagram {
    edge [arrowhead=none];

    "Department" -> "Course"

    "Section" -> "Course"
    "Section" -> "Instructor"
    "Section" -> "Term"

    "Student::Skill" -> "Skill"
    "Student::Skill" -> "Student"

    "Student::Preference" -> "Student"
    "Student::Preference" -> "Section"
    "Student::Preference" -> "Term"

    "Section::RequiredSkill" -> "Section"
    "Section::RequiredSkill" -> "Skill"
    "Section::RequiredSkill" -> "Instructor"

    "Instructor::Preference" -> "Instructor"
    "Instructor::Preference" -> "Term"
    "Instructor::Preference" -> "Section"
    "Instructor::Preference" -> "Student"
}
```

<img width="866" alt="screen shot 2016-02-09 at 11 29 06 am" src="https://cloud.githubusercontent.com/assets/2058205/12928112/8c87449e-cf20-11e5-9f56-c25f8781b750.png">
 