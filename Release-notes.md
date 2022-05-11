## v.3.1.3  
Extended functionality of method 'query' - introduced return_type property:  
When return_type == 'neo4j.Result' - returns result of the query as a raw neo4j.Result object (See https://neo4j.com/docs/api/python-driver/current/api.html#neo4j.Result)  
When return_type == 'data' (default) - returns a list of dictionaries  
When return_type == 'pd' - returns result of the query as a pandas dataframe (See https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)  
When return_type == 'nx' - returns result of the query as a networkx graph (See https://networkx.org/documentation/stable/reference/classes/multidigraph.html)  