# Reasoning
After some time developing the AI we ran into the issue, that multiple discord.py cogs reacted to the same messages, which made bot behavior hard to predict and bugfixing very difficult. We decided to abandon the cog system and implement a simple yet powerful way of handling incoming messages on our own.

# About Modules
In `ai.py` we define a list of objects, called `MODULES`. All AI functionality that has to deal with incoming messages has to be defined in such a module and then added to the `MODULES` list.

Every module has to provide some properties to work in our framework. Most importantly are the `on_message` functions. These are a list of `async` methods, which will be called when the AI receives an event for a message, sent by one of the server members. As parameter these methods will receive the discord.py `Message` object.

When the AI receives an `on_message` event it will pass said event to the listeners of the registered modules in order. This implies that the ordering in the `MODULES` list is important to keep in mind. If certain modules should take priority over others, they should be placed first.

Additionally the methods registered in `on_message` of modules can return `True` to indicate that the passed message was completely handled and no subsequent module should act on this event. This prevents the AI from reacting twice to messages