[[_TOC_]]

# Algemeen


# Voorbeeld Querys

## Tellen acties per maand

~~~~
SELECT  Year(ActionStart) as Jaar , Month(ActionStart) as Maand , count(*) As Aantal
  FROM tblactionlog
  group by Year(ActionStart) , Month(ActionStart)  
  order by Year(ActionStart) , Month(ActionStart)
~~~~

## Tellen Exceptionlog

Let op dat Personid=0 betekent dat er een niet actieve toets aangeroepen is. In de volgende release zal deze fout duidelijker zijn.
~~~~
SELECT count(*) AS Aantal 
, CAST(DateTimeOccured  AS Date) As Datum
  FROM tblexception
  where PersonID <> 0
  group by CAST(DateTimeOccured  AS Date) 
  order by CAST(DateTimeOccured  AS Date) DESC

~~~~
