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

### CommentsDimensions

```
{
	all: <CommentTypes> for all comments
	sections: <CommentTypes> mapped to sections
	authors: <CommentTypes> mapped to authors
	assets: <CommentTypes> mapped to sections
}
```

### CommentTypes

```
{
	all: <CommentStats> for all
	status1: <CommentStatus> for types [accepted|rejected|etc...]

	status1_ratio: // status1 [accept_ratio|reject_ratio|...]

}
```



### CommentStats

Set of stats for any slice of comments

```  
{
	count: // number of comments

	replyCount: // number of replies these comments have received
	replys: [] // the comments that are replies to these comments
	replyers: [] // the users who have replied to these comments
	reply_ratio: // replies / count
			
	replied: // number of these comments that are replies
	repliedTo: [] // comments that these comments are replies to
	repliedToUsers: [] // users whom these comments were replied to
	replied_ratio: // replied / count
			
	readability: <ReadabilityAggregates>
			
}
```

### ReadabilityAggregates

```
	   "aggregates": { // algorithms from atoll
	      "readability_scores.ari": {
	        "count": 5,
	        "max": 11.685919282511215,
	        "mean": 9.087123053503284,
	        "min": 5.437682926829268,
	        "std": 2.5647342782694227
	      },
	      "readability_scores.coleman_liau_index": {
	        "count": 5,
	        "max": 10.3697,
	        "mean": 8.987240000000002,
	        "min": 5.7152,
	        "std": 1.779211327077253
	      },
	      "readability_scores.flesch_kincaid_grade_level": {
	        "count": 5,
	        "max": 10.6562,
	        "mean": 8.15068,
	        "min": 5.0523,
	        "std": 2.2155397368587186
	      },
	      "readability_scores.flesch_reading_ease": {
	        "count": 5,
	        "max": 88.05,
	        "mean": 69.65572,
	        "min": 57.3384,
	        "std": 10.268899084010904
	      },
	      "readability_scores.gunning_fog_index": {
	        "count": 5,
	        "max": 16.0541,
	        "mean": 11.818200000000001,
	        "min": 8.0,
	        "std": 3.001949687120022
	      },
	      "readability_scores.lix": {
	        "count": 5,
	        "max": 43.82466367713005,
	        "mean": 39.39160181155815,
	        "min": 29.81463414634146,
	        "std": 5.06477211447351
	      },
	      "readability_scores.rix": {
	        "count": 5,
	        "max": 4.8,
	        "mean": 3.7274725274725276,
	        "min": 2.2,
	        "std": 1.0024734535123516
	      },
	      "readability_scores.smog_index": {
	        "count": 5,
	        "max": 13.954451150103322,
	        "mean": 10.671888952491551,
	        "min": 8.477225575051662,
	        "std": 2.134831261721335
	      }
	   }
	}  
}





```

