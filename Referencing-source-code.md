# Referencing source code 
Descriptor services can return a link to the source code of the component (service or topic) if the following requirements are met:

1. `BRUTUSIN_RPC_LINK_SOURCE` [environment variable](Configuration) set to `true`
2. The jar containing the component implementation defines a `META-INF/source-repo.txt` with the base url of the source code repository