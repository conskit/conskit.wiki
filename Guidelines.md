### UI-Driven Development

Conskit was designed to support effortless application evolution. Its possible for you to take any approach using the toolkit. You can build all your controllers, actions, bindings and interceptors first or you may even decide to concentrate on the database and the abstractions needed there but, I've learned over the years that:

- To your users, the User Interface (UI) (and their experience (UX) while using it) **_is_** the application
- It's very easy to believe that you know all the functionality that you will need on the server. Even if you've documented all the user requirements and developed an architecture from the same, too often when you get to the UI there's always a "oh, I need this functionality to support this UI feature" momemt or "I need to modify this existing functionality to work with this UI component". If the architecture was not built with enough flexibility you could end up with a hamstrung UI that now needs to be "hacked in" or "bent slightly" to fit into the groves of your backend. In the worst case, you might need to modify some feature on the backend to support the UI but the change there will cause a ripple effect throughout the rest of the architecture. Suddenly you're now considering the pros and cons of making this change while considering time/budget.
- Once your user get the application in their hands, there WILL be changes to the UI. It is almost inevitable. Planning with sketching or prototyping are good ways to get a general idea of what the user wants the application to look like but nothing is going to match up to the value of the feedback from actual use of the application.

The point here is that the UI needs to be treated as a "first class citizen" and not an afterthought. In fact, I believe (and ultimately Conskit's philosphy is) that your architecture should be subservient to the UI. Design your UI and get initial feedback from your audience then divide your UI into discrete deliverables. For each deliverable/feature build the UI component then work your way down to creating the actions, bindings or interceptors that's need to to support it.

### Bindings are your friends

Bindings should NOT be used sparingly. They are more than just resources available to the actions. They act as the adhesive between your application and the outside/third-party world. Should you need to make a change to a library or roll your own, you should NOT need to trouble the core logic of your application unless of course the api/arity has changed but even then it would be smart to build an adapter.

### When to create a module?

Build custom modules in cases where you believe the functionality will be needed in the future. If you find that your module is a bit too dependent on other parts of the application then it should be created within the application and not as a separate project. In fact, its always best to start out building your modules internally and then convert them to external projects once you see prospective value.