Welcome to the Kargo_QA_Release-Notes wiki!

`(([a-zA-Z]+\s?.\s?[0-9]{1,}))`
- this opened it up to accept more than just DM, dm, km, kme, alt, etc
* test string below
``` 
[dm-5, dm-434, dm-996] - Something I want to test
[dm-1095 dm-345 dm-996] - Something I want to test
[dm-1095 - dm-345 - dm-996] - Something I want to test
[dm1095] Something I want to test
[dm 1095] - Something I want to test
dm 1095 : Something I want to test
dm - 232 asodf
DM - 2444 nasdfon
DM-2222 - asdf
[kme-202] - alsdfasd
alt-202 -afasd 
```

 This was soo close to pulling text without using `.replace()`:
- `([^dm](-|^\]).[^dm])()[\w\s]+`
- https://regex101.com/r/O9XZ4R/1/