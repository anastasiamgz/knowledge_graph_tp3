You must have Docker installed to run the notebook.

Execute the following command in your terminal:

docker run \
  --name neo4j-gds \
  -p 7474:7474 \
  -p 7687:7687 \
  -d \
  --env NEO4J_AUTH=neo4j/password \
  --env NEO4J_PLUGINS='["graph-data-science"]' \
  neo4j:latest

Run the notebook
