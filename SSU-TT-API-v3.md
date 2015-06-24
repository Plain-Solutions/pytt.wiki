This API is only one, which is supported right now. API v2 was dropped due to high complexity and lack of some groups support.

Requests are separated in three main categories:

1. [Core requests](#core)
  1. [Get departments](#dep)
  2. [Get department message](#msg)
  3. [Get groups for department](#grp)
  4. [Get group timetable](#tt)
2. [Teacher requests](#teacher)
  1. [Search teacher](#searcht)
  2. [Get teacher's timetable](#ttt)
3. [Support requests](#support)
  1. [Get time references](#tr)
  2. [Get parity references](#pr)


<a name="core" />
# Core requests
<a name="dep" />
##[GET] /3/departments

List departments names, tags and dtypes. Returns list of maps with keys:

* `name` is a fully-qualified official name
* `tag` is a abbreviation used for navigation
* `dtype` is a type of department to indicate difference in time/sequence correlation (see previous request)

Possible statuses:

* 200 - OK

Exmaple answer:
```json
[
  ...,
  {
    "name": "CSIT",
    "tag": "knt",
    "dtype": 1
  },
  ...
]
```

<a name="msg" />
##[GET] /3/departments/\<deptag\>/msg
Get department message (message) for specific departments. Returns map with `info` key, containing the message.

Parameters:

*  `deptag` -  tag of department

Possible statuses:

* 200 - OK
* 404 - Requested department does not exists

Example answer in case of OK:

```json
{
    "info":  "Some crucial info here!"
}
```
Example answer in case of failure:

```json
{
    "message": "No such department"
}
```

<a name="grp" />
##[GET] /3/departments/\<deptag\>/groups
Get group list with names and gtypes/gforms for specific department. Returns list of maps with keys:

* `name` - usually a number of group (251, 141), but sometimes written Cyrillic name.
* `gform` and `gtype` are parameters to differ groups of various modes of studies and educational forms respectively. 

| `gfrom`| `gtype`| Meaning |
|:------:|:------:|---------|
|0|0|full-time specialist|
|0|1|full-time bachelor|
|0|2|full-time masters|
|0|3|full-time pre-doc|
|2|0|evening specialist|
|2|1|evening bachelor|
|2|2|evening masters (if any, not found yet)|

Parameters:

*  `deptag` -  tag of department

Possible statuses:

* 200 - OK
* 404 - Requested department does not exists

Example answer in case of OK:

```json
[
    {
        "name": "111",
        "gform": 0,
        "gtype": 1
    },
    {
        "name": "131",
        "gform": 0,
        "gtype": 0
    },
    ...
]
```

Example answer in case of failure equals the previous request:

```json
{
    "message": "No such department"
}
```

<a name="tt" />
## [GET] /3/departments/\<deptag\>/groups/\<groupname\>?gform=\<gform\>&gtype=\<gtype\>
Get timetable for specific group. Returns list of maps with embedded maps. Each item of the list is a Cell – some time-like coordinate in the timetable grid, which consists of:

* `day` - day of the week from 0 to 5. It's column of the grid
* `time` - sequence of the class from 0 to 7 or 5 during the day (depending on `dtype`). It's row of the grid
* `parity` - can be `even`, `odd` or `full`. Shows parity, the week, when the class is taking place.

Then, map have `subject` submap:

* `name` - the name of the subject
* `begin_date` and `end_date` - some classes on some faculties take place only on distinguished days, not throughout the whole term. If we are back to our grid abstraction, they are being placed to the grid only on these days. PyTT returns all available classes disregarding current date.

Subgroup is a model, which connects part of the group (if any), teacher and location. Teacher has only two fields `name` – obviously a name and `ssu_id` –  internal SSU ID number, which is used for one-to-one correlation, search and teachers' timetables requests.

* `teacher` - teacher model
* `name` - name of subgroup
* `location` - name of location
* `activity` – type of the class, can be `lecture`, `practice` or `laboratory`

Parameters:

* Obligatory:
  * `deptag` – tag of the department
  * `groupname` – name of the group
* Optional via `?k=v&k=v`
  * ?(&)`gfrom` – form of study for the group 
  * ?(&)`gtype` – type of the group

These two optional parameters were introduced to support evening groups and even part-timers, when we'll have them. If these parameters are not supplied, PyTT will try to cast to existing group in department with such name. If multiple groups with the same names (e.g., full-time and evening) exists, then
400 error is raised.

Possible statuses:

* 200 - OK
* 404 - Requested department or group does not exists
* 205 - No timetable for this group
* 400 - Malformed request (multiple groups matching found)

```json
[
    {
        "dtp": {
            "day": 0,
            "time": 0,
            "parity": "full"
        },
        "subject": {
            "name": "Объектно-ориентированное программирование",
            "begin_date": 0,
            "end_date": 0
        },
        "subgroup": {
            "name": "1 под.",
            "location": "12корпус ауд.416Б",
            "teacher": {
                "name": "Батраева Инна Александровна",
                "ssu_id": 132
            },
            "activity": "practice"
        }
    },
    ...
]
```

Example 404 "doesn't exists"

```json
{
    "message": "No such department"
}
```

```json
{
    "message": "No such group"
}
```

Example 205

```json
{
    "message": "No timetable for this group"
}
```

Example 400

```json
{
    "message": "Multiple groups returned"
}
```

<a name="teacher" />
# Teacher requests

<a name="searcht" />
## [GET] /3/teachers?name=\<all|name\>

Search teacher by substring, returns list of maps  of their ids (`ssu_id`) and matched names (`name`)

Parameters:

* (?)`name` substring with name  or `all` - to get all teacehrs (warning, about 7k of them!)

Possible statuses:

* 200 - OK
* 404 - No such teacher
* 400 - Incorrect request (missing ?name) 
Example for 200:

```json
[
     {
          "name": "Самойлов Виктор Геннадиевич",
          "ssu_id": 2942
     },
     ...
]
```

Example 404

```json
{
    "message": "No matching names found"
}
```

Example 400

```json
{
    "message": "This request is only possible with either 'name' or 'name=all' parameters"
}
```

<a name="ttt" />
## [GET] /3/teachers/\<ssu_id\>
Get teacher's timetable by their id. Returns list of maps with embedded maps. Map `group` contains information about the group:

* `department` - is a map of the single key `tag`
* `name`, `gtype`, `gform` corresponds with group model and described above

`dtp` and `subject` maps are equivalent to students' timetables. `subgroup` map doesn't have `teacher` field, other equals students' ones.

Parameteres:

* `ssu_id`: ssu_id to get timetable for

Possible statuses:
        
* 200 - OK
* 205 - No timetable for this teacher
* 404 - Teacher doesn't exists
* 500 - Multiple teachers for one ID. Internal error

Example for 200:

```json
[
    {
        "group": {
            "department": {
                "tag": "knt"
            },
            "name": "211",
            "gform": 0,
            "gtype": 1
        },
        "dtp": {
            "day": 0,
            "time": 1,
            "parity": "full"
        },
        "subject": {
            "name": "Теория автоматов и формальных языков",
            "begin_date": 0,
            "end_date": 0
        },
        "subgroup": {
            "name": "",
            "location": "12корпус ауд.312",
            "activity": "practice"
        }
    },
    ...
]
```

Example for 412

```json
{
    "message": "No timetable for teacher with such ID"
}
```

Example for 404

```json
{
    "message": "Teacher with sud ID doesn't exists"
}
```

Example for 500
```json
{
    "message": "More than one teacher with such ID returned. Please report about this issue to developers ASAP"
}
```



<a name="support" />
# Support requests

<a name="tr" />
##[GET] /3/times

List all the available Time References. Some departments in SSU has their own timetable times, so we share it from server now and do not hardcode in apps. 

Returns times of classes in their sequential order organised by `dtype`.

* `dtype` can be 0, 1 or 2. 0 is SSU general departments, 1 is CRE and 2 is Yablochkov's College
* `times` is a list of maps with:
  * `sequence` - order of class
  * `begin` – time in format HH:MM of class start
  * `end` – same, of class finish


Possible statuses:

 * 200 - OK

Example answer:
```json
[
    { "dtype": 1,
      "times": [ { "sequence": 0,
                 "begin": "08:20",
                 "end": "09:50" },
                 ...
               ]
    },
    ...
]
```

<a name="pr" />
## [GET] 3/parity?day=<all|YYYY-MM-DD|none|today>
Get current parity (automatically calculated). Thanks to Vadim Kiselev for sharing the algorithm. Return data depends on request parameter

Parameters:
* (?)`day=`:
  * if not passed or `today` returns today parity as map with key `is_even` and value `false` or `true`,   
  * `all` -> enlist all the DB records. Will return list of maps with keys:
    * `begin_day`, `end_day` - dates as YYYY-MM-DD of the week
    * `is_even` – `true` or `false`
  * `YYYY-MM-DD` – same as `today`, but for selected data

Possible statuses:

* 200 - OK
* 500 - No date for today found in DB. That's internal error.
* 400 - in case day=YYYY-MM-DD - date malformed or reference doesn't exists (yet) for this day

Exaple for 200 OK (`?day` absent or `?day=today` or `?day=YYYY-MM-DD`):
```json
{
  "is_even": false
}
```

Example for 200 OK (?day=all)

```json
[
    {
        "begin_day": "2014-09-01",
        "end_day": "2014-09-07",
        "is_even": true
    },
    {
        "begin_day": "2014-09-08",
        "end_day": "2014-09-14",
        "is_even": false
    },
     ...
]
```

Examples for 500:

In case `day=today`:

```json
{
    "message": "Today date wasn\'t found in the database, something went horribly wrong. Please report about this issue to developers ASAP"
}
```

In case `day=all`:

```json
{
    "message": "No dates were found in the database, something went horribly wrong. Please report about this issue to developers ASAP"
}
```

In case multiple dates:

```json
{
    "message": "More than one parity for the date returned, something went horribly wrong. Please report about this issue to developers ASAP"
}
```

Example for 400:

```json
{
    "message": "Input date is incorrect and/or doesn\'t match YYYY-MM-DD'"
}
```




