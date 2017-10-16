# An intro to cogs
Cogs are basically extensions to discord bots that add new events and commands. These cogs make bots more reliable and introduce new features.
```python
import discord
from discord.ext import commands

class MyCog:
    def __init__(self, bot):
        self.bot = bot
    
    @commands.command()
    async def hello(self):
        await self.bot.say("Amazing!")

def setup(bot): bot.add_cog(MyCog(bot))
```
# How do I make one?
First, make sure you have all of the libraries necessary. Let's make a cog that throws a pokeball. First, you'll need to import discord's commands extension.

`will finish later`