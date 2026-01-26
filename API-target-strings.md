
Our high-level APIs such as GrpcChannelFactory and GrpcChannelBuilderCustomizer accept a "target" string which is described as follows. 

NOTE: From Grpc.newChannelBuilder

The "target" string can be either a valid {@link NameResolver}-compliant URI, an authority string, or the name of a user-configured channel.

A {@code NameResolver}-compliant URI is an absolute hierarchical URI as defined by {@link java.net.URI}.

Example URIs:
	"dns:///foo.googleapis.com:8080"
	"dns:///foo.googleapis.com"
	"dns:///%5B2001:db8:85a3:8d3:1319:8a2e:370:7348%5D:443"
	"dns://8.8.8.8/foo.googleapis.com:8080"
	"dns://8.8.8.8/foo.googleapis.com"
	"zookeeper://zk.example.com:9900/example_service"  

An authority string will be converted to a {@code NameResolver}-compliant URI, which has the scheme from the name resolver with the highest priority (e.g. {@code "dns"}), no authority, and the original authority string as its path after properly escaped.

Example authority strings:
	"localhost"
	"127.0.0.1"
	"localhost:8080"
	"foo.googleapis.com:8080"
	"127.0.0.1:8080"
	"[2001:db8:85a3:8d3:1319:8a2e:370:7348]"
	"[2001:db8:85a3:8d3:1319:8a2e:370:7348]:443"

A user-configured channel, also referred to as a "named" channel, is a pre-configured channel.
When using Spring Boot, this is provided via GrpcClientProperties (i.e. `spring.grpc.client.channels.my-channel.*` in application properties).

Example "named" channels:
The target string would be "my-channel" and application properties like this:
```yaml
spring:
	grpc:
		client:
			channel:
				my-channel:
					address: localhost:9999
```



The boot customizer was using an "authority" (which is ultimately a uri) but the impl was expecting a "named" target. 

Really this becomes an issue when we are trying to determine things by uri string (prefix, startswith, etc) and the uri may directly be the target string or indirectly the virtual target and the passed in target is the name of the user-configured channel.

