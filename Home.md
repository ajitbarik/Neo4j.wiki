### Author Relation Model

#### Algorithm Queries

- **To create `Content - createBy -> User:author` relation**

`MATCH (usr:User{type:'author'}), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}) WHERE usr.IL_UNIQUE_ID = cnt.portalOwner MERGE (cnt)-[r:createdBy]->(usr)`

- **To set `contentCount` property value on User:author node**

`MATCH (usr:User {type:'author'})<-[r:createdBy]-(cnt: domain{IL_FUNC_OBJECT_TYPE:'Content'}) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] WITH usr,count(cnt) as cc SET usr.contentCount = cc`

- **To set `liveContentCount` property value on User:author node**

`MATCH (usr:User {type:'author'})<-[r:createdBy]-(cnt: domain{IL_FUNC_OBJECT_TYPE:'Content'}) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] WITH usr,count(cnt) as cc SET usr.liveContentCount = cc`

- **User:author - uses -> Concept relation with default property values**

`MATCH (usr:User {type:'author'}), (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'}) MERGE (usr)-[r:uses{contentCount:0, liveContentCount:0}]->(cnc)`

- **To set `contentCount` property value on User:author -uses-> Concept relation.**

`MATCH (usr:User {type:'author'}), (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'}) MATCH path = (usr)<-[:createdBy]-(cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'})-[nc:associatedTo]->(cnc), (usr)-[r:uses]->(cnc) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] WITH r, count(cnt) AS cc SET r.contentCount=cc`

- **To set `liveContentCount` property value on `User:author -uses-> Concept` relation**

`MATCH (usr:User {type:'author'}), (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'}) MATCH path = (usr)<-[:createdBy]-(cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'})-[nc:associatedTo]->(cnc), (usr)-[r:uses]->(cnc) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] WITH r, count(cnt) AS cc SET r.liveContentCount=cc`

- **To set `conceptCount` property value on User:author**

`MATCH p=(usr: User {type:'author'})-[r:uses]-(cnc: domain{IL_FUNC_OBJECT_TYPE:'Concept'}) WHERE r.contentCount > 0 WITH usr, count(p) AS cncCount SET usr.conceptsCount=cncCount`

- **To create `User:author-createdIn->Language` relation with default property values**

`MATCH (usr :User {type:'author'}), (lan:Language) MERGE (usr)-[r:createdIn{contentCount:0, liveContentCount:0}]->(lan)`

- **To set `contentCount` property value on `User:author-createdIn->Language` relation**

`MATCH (usr:User {type:'author'}), (lan:Language), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}), (usr)-[r:createdIn]->(lan) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] AND cnt.portalOwner = usr.IL_UNIQUE_ID AND lan.IL_UNIQUE_ID IN extract(language IN cnt.language | lower(language)) WITH r, count(cnt) AS cc SET r.contentCount=cc`

- **To set `liveContentCount` property value on User:author -createdIn-> Language relation**

`MATCH (usr:User {type:'author'}), (lan:Language), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}), (usr)-[r:createdIn]->(lan) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] AND cnt.portalOwner = usr.IL_UNIQUE_ID AND lan.IL_UNIQUE_ID IN extract(language IN cnt.language | lower(language)) WITH r, count(cnt) AS lcc SET r.liveContentCount=lcc")`

- **Create `ContentType` Node**

`CREATE (cntt1: ContentType {IL_UNIQUE_ID: 'worksheet', name: 'Worksheet'}), (cntt2: ContentType {IL_UNIQUE_ID: 'story', name: 'Story'}), (cntt3: ContentType {IL_UNIQUE_ID: 'game', name: 'Game'}), (cntt4: ContentType {IL_UNIQUE_ID: 'collection', name: 'Collection'})`

- **To create `User:author-uses->ContentTupe` relation with default property values**

`MATCH (usr :User {type:'author'}), (cntt:ContentType) MERGE (usr)-[r:uses{contentCount:0, liveContentCount:0}]->(cntt)`

- **To set `contentCount` property value on `User:author -uses-> ContentType` relation**

`MATCH (usr:User {type:'author'}), (cntt:ContentType), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}), (usr)-[r:uses]->(cntt) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] AND cnt.portalOwner = usr.IL_UNIQUE_ID AND cntt.IL_UNIQUE_ID IN extract(conType IN cnt.contentType | lower(conType)) WITH r, count(cnt) AS cc SET r.contentCount=cc`


- **To set `liveContentCount` property value on User:author-uses->ContentType relation**

`MATCH (usr:User {type:'author'}), (cntt:ContentType), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}), (usr)-[r:uses]->(cntt) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] AND cnt.portalOwner = usr.IL_UNIQUE_ID AND cntt.IL_UNIQUE_ID IN extract(conType IN cnt.contentType | lower(conType)) WITH r, count(cnt) AS lcc SET r.liveContentCount=lcc`

#### CleanUp Queries

- **To delete `Content-createdBy->User:author` relation**

`MATCH (usr :User {type:'author'})<-[r:createdBy]-(cnt :domain{IL_FUNC_OBJECT_TYPE:'Content'}) DELETE r`

- **To delete `User-uses->Concept` relation**

`MATCH (usr :User {type:'author'})-[r:uses]->(cnc :domain{IL_FUNC_OBJECT_TYPE:'Concept'}) DELETE r`

- **To delete `User-createdIn->Language` relation**

`MATCH (usr:User {type:'author'})-[r:createdIn]->(lan:Language) DELETE r`

- **To delete user nodes along with its relations**

`MATCH(ee:User{type: 'author'}) DETACH DELETE ee")`

- **To delete `ContentType Node`**

`MATCH (cntt: ContentType) detach delete cntt`

#### Indexing Query

`CREATE INDEX ON :User(type)`

### Content Language Relation Model

#### Algorithm Queries

- **Get Language**

`MATCH (cnt:domain{IL_FUNC_OBJECT_TYPE: 'Content'}) WHERE lower(cnt.contentType)IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] RETURN cnt.language`

- **Content -expressedIn-> Language**

`MATCH (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}), (lan:Language{}) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] AND lan.IL_UNIQUE_ID IN extract(language IN cnt.language | lower(language)) CREATE (cnt)-[r:expressedIn]->(lan) RETURN r`

- **To set `contentCount` in Language**

`MATCH (cnt:domain{IL_FUNC_OBJECT_TYPE: 'Content'}), (lan:Language{}) WHERE lower(cnt.contentType)IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] MATCH p=(cnt)-[r:expressedIn]->(lan) WITH lan, COUNT(p) AS cc SET lan.contentCount = cc`

- **To set `liveContentCount` in Language**

`MATCH (cnt:domain{IL_FUNC_OBJECT_TYPE: 'Content'}), (lan:Language{}) WHERE lower(cnt.contentType)IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] OPTIONAL MATCH p=(cnt)-[r:expressedIn]->(lan) WITH lan, COUNT(p) AS lcc SET lan.liveContentCount = lcc`

#### CleanUp Queries

`MATCH (lan:Language{}) DETACH DELETE lan`


### Content Asset Relation Model

#### Algorithm Queries

- **To set the default value for `contentCount` & `liveContentCount`**

`MATCH (ast:domain{IL_FUNC_OBJECT_TYPE:'Content', contentType:'Asset'}) SET ast.contentCount=0, ast.liveContentCount=0;`
            
- **To set `contentCount` in Asset**

`MATCH (ast:domain{IL_FUNC_OBJECT_TYPE:'Content', contentType:'Asset'}), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}) MATCH p=(ast)<-[r:uses]-(cnt) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] WITH ast, COUNT(p) AS cc SET ast.contentCount = cc`

- **To set `liveContentCount` in Asset**
            
`MATCH (ast:domain{IL_FUNC_OBJECT_TYPE:'Content', contentType:'Asset'}), (cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'}) MATCH p=(ast)<-[r:uses]-(cnt) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] WITH ast, COUNT(p) AS lcc SET ast.liveContentCount = lcc");`

#### CleanUp Queries

- **To delete Content-uses->Asset relations**

`MATCH (cnt: domain) - [r: uses] -> (ast: domain) where ast.contentType = 'Asset' DELETE r")`

### Concept Language Relation Model

#### Algorithm Queries

- **To create `Concept - usedIn -> Language` relation & set `contentCount` property value on the relation**

`MATCH (lan:Language), (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'}) OPTIONAL MATCH p=(lan)<-[ln:expressedIn]-(cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'})-[nc:associatedTo]->(cnc) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Draft', 'Review', 'Live'] WITH cnc, lan, CASE WHEN p is null THEN 0 ELSE COUNT(p) END AS cc MERGE (cnc)-[r:usedIn{contentCount: cc}]->(lan) RETURN r`

- **To set `liveContentCount` property value on `Concept - usedIn -> Language` relation**

`MATCH (lan:Language), (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'}) OPTIONAL MATCH p=(lan)<-[ln:expressedIn]-(cnt:domain{IL_FUNC_OBJECT_TYPE:'Content'})-[nc:associatedTo]->(cnc) WHERE lower(cnt.contentType) IN ['story', 'game', 'collection', 'worksheet'] AND cnt.status IN ['Live'] WITH cnc, lan, CASE WHEN p is null THEN 0 ELSE COUNT(p) END AS lcc MATCH (cnc)-[r:usedIn]->(lan) SET r.liveContentCount = lcc")`

#### CleanUp Queries

- **To delete `Concept - usedIn -> Language` relation**
`MATCH (cnc:domain{IL_FUNC_OBJECT_TYPE:'Concept'})-[r:usedIn]->(lan:Language) DELETE r`

### Creation Recommendation Enrichment Model

- **To set confidence and lift for uses relationship between Author and Concept for specific Author**

`MATCH (cnt:domain {IL_FUNC_OBJECT_TYPE:"Content"}) 
where cnt.contentType in ["Game", "Worksheet", "Story", "Collection"] and cnt.status in ["Live", "Draft"] 
WITH count(cnt) as ncount
MATCH (usr:User{type: 'author',name:'Arinjay Singhai'})-[r:uses]-(cnc:domain{IL_FUNC_OBJECT_TYPE:"Concept"})
WHERE cnc.contentCount > 0
WITH r, ncount, CASE WHEN usr.contentCount is 0 THEN 0 ELSE toFloat(r.contentCount)/(toFloat(usr.contentCount)) as confidence, CASE WHEN usr.contentCount is 0 THEN 0 ELSE (toFloat(r.contentCount)*toFloat(ncount))/(toFloat(usr.contentCount)*toFloat(cnc.contentCount)) as lift 
SET r.confidence = confidence, r.lift = lift`

- **To set confidence and lift for uses relationship between Author and Concept for All Author**

`MATCH (cnt:domain {IL_FUNC_OBJECT_TYPE:"Content"}) where cnt.contentType in ["Game", "Worksheet", "Story", "Collection"] and cnt.status in ["Live", "Draft"] WITH count(cnt) as ncount MATCH (usr:User{type: 'author'})-[r:uses]-(cnc:domain{IL_FUNC_OBJECT_TYPE:"Concept"}) WHERE cnc.contentCount > 0 WITH r, ncount, CASE usr.contentCount WHEN 0 THEN 0 ELSE toFloat(r.contentCount)/(toFloat(usr.contentCount)) END as confidence, CASE usr.contentCount WHEN 0 THEN 0 ELSE (toFloat(r.contentCount)*toFloat(ncount))/(toFloat(usr.contentCount)*toFloat(cnc.contentCount)) END as lift SET r.confidence = confidence, r.lift = lift`

- **To get a list of concept sorted by lift and confidence for a specific author**

`MATCH path = (usr:User{type: 'author',name:'Arinjay Singhai'})-[r:uses]-(cnc:domain{IL_FUNC_OBJECT_TYPE:"Concept"})
where cnc.contentCount > 0
return cnc.identifier, cnc.liveContentCount, r.confidence as conf , r.lift as lift ORDER BY lift DESC, conf DESC, cnc.liveContentCount ASC`

- **To get a list of concept sorted by lift and confidence for all author**

`MATCH path = (usr:User{type: 'author'})-[r:uses]-(cnc:domain{IL_FUNC_OBJECT_TYPE:"Concept"}) where cnc.contentCount > 0 AND r.lift > 1 return usr.name, cnc.identifier, cnc.liveContentCount, r.confidence as conf , r.lift as lift ORDER BY lift DESC, conf DESC, cnc.liveContentCount ASC`

- **To set confidence and lift for createdIn relationship between Author and Language for all Author**

`MATCH (cnt:domain {IL_FUNC_OBJECT_TYPE:"Content"}) 
where cnt.contentType in ["Game", "Worksheet", "Story", "Collection"] and cnt.status in ["Live", "Draft"] WITH count(cnt) as ncount
MATCH (usr:User{type:'author'})-[r:createdIn]->(lan:domain{IL_FUNC_OBJECT_TYPE:'Language'})
WHERE lan.contentCount > 0
WITH r, ncount, CASE usr.contentCount WHEN 0 THEN 0 ELSE toFloat(r.contentCount)/(toFloat(usr.contentCount)) END as confidence, CASE usr.contentCount WHEN 0 THEN 0 ELSE (toFloat(r.contentCount)*toFloat(ncount))/(toFloat(usr.contentCount)*toFloat(lan.contentCount)) END as lift 
SET r.confidence = confidence, r.lift = lift`

- **To get a list of language sorted by lift and confidence for a specific author**

`MATCH (usr:User{type:'author', name:'Arinjay Singhai'})-[r:createdIn]->(lan:domain{IL_FUNC_OBJECT_TYPE:'Language'})
where lan.contentCount > 0
return lan.name, lan.liveContentCount, r.confidence as conf , r.lift as lift ORDER BY lift DESC, conf DESC , lan.liveContentCount ASC`

- **To get a list of language sorted by lift and confidence for a all author**

`MATCH (usr:User{type:'author'})-[r:createdIn]->(lan:domain{IL_FUNC_OBJECT_TYPE:'Language'})
where lan.contentCount > 0
return usr.name, lan.name, lan.liveContentCount, r.confidence as conf , r.lift as lift ORDER BY lift DESC, conf DESC , lan.liveContentCount ASC`


- **To set confidence and lift for uses relationship between Author and ContentType for all Author**

`MATCH (cnt:domain {IL_FUNC_OBJECT_TYPE:"Content"}) 
where cnt.contentType in ["Game", "Worksheet", "Story", "Collection"] and cnt.status in ["Live", "Draft"] WITH count(cnt) as ncount
MATCH (usr:User{type:'author'})-[r:uses]->(cntt:ContentType)
WHERE cntt.contentCount > 0
WITH r, ncount, CASE usr.contentCount WHEN 0 THEN 0 ELSE toFloat(r.contentCount)/(toFloat(usr.contentCount)) END as confidence, CASE usr.contentCount WHEN 0 THEN 0 ELSE (toFloat(r.contentCount)*toFloat(ncount))/(toFloat(usr.contentCount)*toFloat(cntt.contentCount)) END as lift 
SET r.confidence = confidence, r.lift = lift`

- **To get a list of ContentType sorted by lift and confidence for a all author**

`MATCH (usr:User{type:'author'})-[r:createdIn]->(cntt:ContentType)
where cntt.contentCount > 0
return usr.name, cntt.name, cntt.liveContentCount, r.confidence as conf , r.lift as lift ORDER BY lift DESC, conf DESC , cntt.liveContentCount ASC`