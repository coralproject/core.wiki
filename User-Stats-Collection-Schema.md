# Stats Collection Schema

The following data packets are calculated by the stats layer.  


## users_stats

The users_stats collection contains all of the fields in the users table with the addition of a stats field.  

### Why another collection?

Stats objects will be huge.  Having a separate collection will allow all non stats related queries to run as expected against the users table without returning a tremendous amount of unneeded data.

```
{

	... all fields from users collection

	stats: <UserStats>
	
}

```



### UserStats

The highest level stats object.  This is what gets put in the _stats_ field of each document in the users_stats table.

```
{
  actions: <UserActions>
  comments: <UserComments>
}
```


## Stats Object Schemas

Each Stats Object will have this schemas:

### Dimension Interface

Many of the schemas will contain subdocuments for each dimension that we're providing breakdowns over.  


### ActionStats

This is the atomic type for one slice of stats.

```
{
	count: // number of total actions performed
	users: {   // array of users performed actions on
		"user_id": count
  	},
        sections: []
  	comments: [] // array of comments ...
  	assets: [] 
}

```

### ActionDimensions 

```

{
	all: <ActionStats> for all the actions provided
	type1: <ActionStats> for this type  (aka, likes, recomments, etc..)
	type2:
	...
}

```


### UserActions

```

{
  	  performed: <ActionDimensions> for all actions performed _by this user_
  	  received: <ActionDimensions> for all actions performed _on this user_ by other users
}

```



### UserComments

UserComments embeds CommentsDimensions

```  
<CommentsDimensions>
```
