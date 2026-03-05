Scaling : how to handle noise?

## Vertical Scaling
adding more ram, cpu to existing server

## Horizontal Scaling
adding more servers
instead one big machine, 100 small once

### my implementation
it uses horizontal scaling by cloning fastify function across multiple nodes to handle load in parallel

## Caching
we implement connection caching in mongo.ts using mongoclient for globalcaching

