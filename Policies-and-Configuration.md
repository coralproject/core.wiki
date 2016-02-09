# Policies and Configuration

Policy and Config is defined globally at the application level and specifically at the Plugin level.

Both configuration and policies can be delivered via:

* Files, local or remote
* Resources, such as a DB or Cache
* Environment variables

## Policies

Policy covers the way data is handled, including matters of validation, security and privacy.

**Situation**: we need to implement Coral products for a lot of clients with differing validation, security and privacy policies.

**Goal**: to provide flexibility in all matters of data handling through configuration, especially concerning validation, security and privacy.

**Solution**: Policies are instructions *placed on* datums (db fields), items (db tables), files, etc... when they are *mapped to* various data actions.  

Policies are hierarchical.  Each plugin can set policies for the data it deals with.  These are overridden by Application level policies.  This provides a convenient way of setting global policy in one place and not having to worry.  Special exemptions can be made using more specific references, such as *plugin.datum*.

**Example**: 

A publisher wants to:

* hash all emails and names in all log files
* only ever broadcast obscured emails, i.e.: davidjerwin@gmail.com => d****n@gmail.com
* set up an 'anonymous' drop form
	* emails entered here are hashed before being stored in the db
	* emails entered here are never logged or broadcasted at all (not even the hashed value)

Policy snippet:

	datums: {
	
		// set global default policies
		"app": {
			"name": {
				"log": {
					"filter": md5Method // davidjerwin@gmail.com => 7c2fdc656057dcb9302f4197717add90
				}
			},
			"email": {
				"log": {
					"filter": md5Method 
				},
				"client": {
					"filter": obscuringMethod  // davidjerwin@gmail.com => d****n@gmail.com
				}		
			},
		
		},
		
		// This form plugin is more secure.  
		// Store encrypted in db, and never log or broadcast emails.
		"myform.email": {
			"db": {
				"filter": md5Method
			},
			"client": {
				"hide": true 
			},
			"log": {
				"hide": true 
			}
			
		},
		
		...
	}


## Configuration

Configuration describes how the application works and handles user/pass issues.

### Application level config

App Config is responsible for:

* Identifying the Coral application
* Providing Resource hosts, logins, passwords, parameters, etc...
* App Workflows and Steps
* Global defaults / overrides
* Environment, logging and debugging  
* "Plugin as a process" control?


### Plugin level config

* Identifying plugin requirements (resources, other plugins)
* Describing Items and Datums
* Describing Workflows and Steps


	
