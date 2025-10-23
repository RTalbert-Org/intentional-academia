
Last year: [[<% tp.date.now("YYYY-MM-DD-dddd","P-1Y") %>]]
Yesterday: [[<% tp.date.yesterday("YYYY-MM-DD-dddd") %>]]
Tomorrow: [[<% tp.date.tomorrow("YYYY-MM-DD-dddd") %>]]
This week: [[<% tp.date.now("YYYY-[W]WW") %>]]

**On this day in my journal:** 
```dataview
LIST FROM "Journal"
WHERE file.cday.month = date(now).month AND file.cday.day = date(now).day
SORT file.cday ASC
```

## 🌇 Morning Review 

### Last night, I...

### One thing I am looking forward to today is...

### A challenge I am facing today is...

---

```todoist
name: "Priority tasks"
filter: "p1 | p2 | today"
sorting: [priorityDescending]
```

---

![[Meditations#^3ce855]]


## 📓 Daily Log 


## 📔 Today's Notes

```dataview
TABLE file.path AS path, tags
WHERE file.mday = this.file.cday
SORT file.ctime asc
```


--- 

## ☑ Shutdown Review 

- [ ] Inbox zero 
	- [ ] talbertr@gvsu.edu
	- [ ] talbertr@mail.gvsu.edu
	- [ ] robert.talbert@gmail.com
	- [ ] Google Keep -- Inbox list and general notes 
	- [ ] ToDoist 
- [ ] Check in on Envisioned Week in weekly note
- [ ] Update OKR progress on Quarterly note 

Three wins: 
- 

Three challenges: 
- 

Three things I learned: 
- 


One thing I am grateful for: 
- 

## 🌃 Evening Plans 


> [!check] SHUTDOWN COMPLETE
>
