Welcome to the skywalker-graphQL wiki!
skywalker-sport admin SkyWalker pool:
http://34.87.21.221:8000/subgraphs/name/SkyWalker/graphql?query=%7B%0A%20%20createMarketEvents(orderBy%3A%20timestamp%2Cfirst%3A10%20orderDirection%3A%20desc)%20%7B%0A%20%20%20%20id%0A%20%20%20%20timestamp%0A%20%20%20%20marketCreator%0A%20%20%20%20outcomes%0A%20%20%20%20maxPrice%0A%20%20%20%20minPrice%0A%20%20%20%20topic%0A%20%20%20%20marketCreationFee%0A%20%20%20%20block%0A%20%20%20%20address%0A%20%20%20%20universe%0A%20%20%20%20%0A%20%20%20%20market%20%7B%0A%20%20%20%20%20%20id%0A%20%20%20%20%20%20description%0A%20%20%20%20%20%20marketType%0A%20%20%20%20%20%20extraInfoRaw%0A%20%20%20%20%20%20status%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D


check example-graph repo to create and deploy skywalk sport graphQL