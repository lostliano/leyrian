
### Vokabular

```dataview
TABLE Leyrisch, Deutsch, Beispielsatz, Wortart
FROM "Leyrisch"
WHERE contains(tags, "wort-eintrag")
SORT Leyrisch ASC
```


---
### Nomen
```dataview
TABLE Leyrisch, Deutsch, Beispielsatz
FROM "Leyrisch"
WHERE contains(tags, "nomen")
SORT Leyrisch ASC
```

---
### Verben
```dataview
TABLE Leyrisch, Deutsch, Beispielsatz
FROM "Leyrisch"
WHERE contains(tags, "verb")
SORT Leyrisch ASC
```