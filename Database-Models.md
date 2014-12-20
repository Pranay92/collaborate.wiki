The database has following models:

**Person**  

````
{
  name : {
    first : string, 
    last : string
  },
  email : string,
  created : timestamp,
  _id : ObjectId() 
}
````
**Personal Message**  

````
{
  _id : ObjectId(), 
  from : ObjectId(),
  to : ObjectId(),
  content : string,
  created : timestamp
} 
````

**Group** 

````
{
  _id : ObjectId(), 
  members : Array, 
  admin : ObjectId(),
  about : string,
  created : timestamp
}
````

**Group Message** 

````
{
  _id : ObjectId(), 
  from : ObjectId(),
  content : string,
  created : timestamp 
}
````