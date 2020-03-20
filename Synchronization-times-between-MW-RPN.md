
#### Services
```
pdf             Policy PDF creator  
mail            Policy PDF mail sender  
fx              File Updater (shared files, insurance rules)  
tx              Template Updater (policy templates)  
fi              File Import (promo codes from xls)  
import          Import From RPN1  
numbers         Import contract numbers from RPN1  
export          Export To RPN1  
prolongation    Prolongation data import from RPN1  
blc             BE log cleaning  
ntfbelog        BE log mail notification  
lkimport        Client Portal import from RPN1,Online  
```

#### Schedule

##### prod
```
pdf (*/10)
mail (*/15)
fx ((7-19):(5,35)) -> import
tx ()
fi ((7-19):*/5)
import ((7-19):30) -> tx
export (6,8,10,12,14,16,18,20) -> numbers
prolongation (7)
lkimport (4:21)
blc (3:33)
ntfbelog (*/7)
```

##### preprod
```
pdf (*/10)
mail (*/15)
fx (false)
tx (false)
fi (false)
import ((7-19):20)
export (7,9,11,13,15,17,19) -> numbers
prolongation (9)
lkimport (3:37)
blc (3:33)
ntfbelog (*/7)
```

##### test
```
pdf (*/10)
mail (*/15)
fx ((7-21):*/11) -> import
tx ()
fi ((7-21):*/5)
import ((7-21):(7,22,37,52)) -> tx
export ((7-21):*/12) -> numbers
prolongation (10,12,14)
lkimport (*:(21,51))
blc (3:33)
ntfbelog (*/7)
```

##### dev
```
pdf (*/10)
mail (*/15)
fx (false)
tx (false)
fi (false)
import ((7-21):(10,25,40,55))
export ((7-21):*/15) -> numbers
prolongation ((10,12,14):30)
lkimport (*/11)
blc (3:33)
ntfbelog (*/7)
```
