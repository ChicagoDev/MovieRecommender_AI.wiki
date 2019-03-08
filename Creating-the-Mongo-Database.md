I created a small function to bring the credits into the MongoDB locally. All credits uploaded successfully:


`def a_credit(panda_row_tuple):`
    `credit_table_column_id = panda_row_tuple[3]`
    `cast = ast.literal_eval(panda_row_tuple[2])`
    `crew = ast.literal_eval(panda_row_tuple[2])`
    
    `return {"_omdb_id": credit_table_column_id, "cast": cast, "crew": crew}`

`import pprint as pp`
`from pymongo import MongoClient`

`client = MongoClient('localhost', 27017)`
`db = client.MovieRecommender`
`credits_coll = db['credits']`
 
`uploaded = 0`
`ids = []`
`for row in credits.itertuples():`
    `try:`
        `credit_id = credits_coll.insert_one(a_credit(row)).inserted_id`
        
    `except:`
        `pass`
    `ids.append(credit_id)`
    `uploaded += 1`