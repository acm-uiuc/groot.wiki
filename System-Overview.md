Groot Seems complicated but is only so due to how github layout repos.

Groot is currently comprised of a variety of components 
Clients:
- [Desktop Frontend](https://github.com/acm-uiuc/groot-desktop-frontend) 
- [Display]()
- [Voz](https://github.com/acm-uiuc/groot-voz) 

Services: 
- [Groups](https://github.com/acm-uiuc/groot-groups-service)
- [Users](https://github.com/acm-uiuc/groot-users-service) 
- [Recruiters](https://github.com/acm-uiuc/groot-recruiters-service) 
- [Quotes](https://github.com/acm-uiuc/groot-quotes-service) 
- [Merch](https://github.com/acm-uiuc/groot-merch-service) 
- [Events](https://github.com/acm-uiuc/groot-evemts-service) 
- [Meme](https://github.com/acm-uiuc/groot-meme-service)
- [Credits](https://github.com/acm-uiuc/groot-credits-service)
- [Gigs](https://github.com/acm-uiuc/groot-gigs-service)
- Auth- 3rd party provided by atlassian crowd

[API Gateway](https://github.com/acm-uiuc/groot-api-gateway)


Basically what happens is services each provide and maintain an API that provides specific functionality. Those APIs are aggregated in the API Gateway giving the appearance of a large unified system. Now any client or another service for that matter can just treat the gateway as the source of all info in groot. This gives us a nice flexible architecture where we can integrate 3rd party services and treat them equally to our first part services.

### Then What is Arbor?
Our API Gateway is written with a framework we created called Arbor. It defines most of the middleware within the API Gateway, things like routing, proxy, application authorization, and data sanitation. It means that the groot developers just need to define routes to their API and everything just works. 