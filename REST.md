```yaml
все запросы возвращают статус 200
если path пустой то работает в рут директории
создать темплейт
templates/create?path=derictory1.directory2
request
{
   "name": "fdsafdsaf",
   "config": "json-string-config"
}
responce
{
  "success": "true || false",
  "error": "error-string"
}

templates/update?path=derictory1.directory2
request
{
   "name": "fdsafdsaf"
   "config": "json-string-config"
}
responce
{
  "success": "true || false",
  "error": "error-string"
}

templates/createDirectory?path=derictory1.directory2
request
{
   "name": "fdsafdsaf"
}
responce
{
  "success": "true || false",
  "error": "error-string"
}
если name это директория то удаляем рекурсивно все что внутри
а если name это флоу то удаляем конкретно его
templates/rm?path=derictory1.directory2
request
{
   "name": "fdsafdsaf"
}
responce
{
  "success": "true || false",
  "error": "error-string" 
// 1 такого флоу || директории не найдено
// 2 
}
templates/validate/yaml||json
request
{
   "value": "config string"
}
responce
{
  "success": "true || false",
  "error": "error-string" 
// номер строки и причина невалидного синтаксиса
}
```