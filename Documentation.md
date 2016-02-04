Components and messages can be documented using [Markdown](https://daringfireball.net/projects/markdown/).

# Components
Actions and topics can be documented by different means:
- By annotating the class with [`@Description`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/Description.java)
- By making the class implement the interface [`Descriptible`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/Descriptible.java)

# Messages
Input and output messages can be documented using [`@JsonProperty`](https://github.com/brutusin/json#standard-schema-properties)