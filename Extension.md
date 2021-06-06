## How does extensions works?
Grace loads the extensions automatically at start. In `__main__.py`, the bot gets all acceptable modules in the `extensions` folder by calling `get_extensions` located in `utils/extensions.py` and pass the extensions to the bot's method `load_extensions`. 

## How to add an extensions?
Extensions inherit from the [**commands.Cog**](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html) object of discord.py. 

### Extension guidelines
- A Cog **must** have it's own file. If multiple files are necessary for your extension, put all the files in a folder with the same name of the cog.
- An extension **must** provide a collection of similar commands or functionalities. For example, a math extension shouldn't implement a command unrelated to mathematics. 
- A cog **must** have a `setup` function in the file or it won't be loaded by the bot.
- Commands **must** have an `help` and `usage`  parameter.

## Example
#### A simple generic example of the structure of a cog.
```python
from discord.ext.commands import Cog, command
        
class CogName(Cog):
    def __init__(self, bot):
        self.bot = bot
        
    @commands.command(help='Explain what is this command', usage='How to use this command')
    async def my_command(self, ctx):
        # do something here


def setup(bot):
    bot.add_cog(CogName(bot))
```

#### A more realistic example for a cog.
```python
from discord.ext.commands import Cog, command
        
class SimpleCalculator(Cog):
    def __init__(self, bot):
        self.bot = bot
        
    @commands.command(help='Add two number together', usage='add <addend> <addend>')
    async def add(self, ctx, first_addend, second_addend):
        sum = first_addend + second_addend

        await ctx.send(f"{first_addend} + {second_addend} = {sum}")

    @commands.command(help='Subtract a number from the other', usage='subtract <minuend> <subtrahend>')
    async def subtract(self, ctx, minuend, subtrahend):
        difference = minuend - subtrahend

        await ctx.send(f"{minuend} - {subtrahend} = {difference}")

    @commands.command(help='Multiply a number by another one', usage='multiply <multiplicand> <multiplier>')
    async def multiply(self, ctx, multiplicand, multiplier):
        product = multiplicand * multiplier

        await ctx.send(f"{multiplicand} x {multiplier} = {product}")

    @commands.command(help='Divide a number by another one', usage='divide <dividend> <divisor>')
    async def divide(self, ctx, dividend, divisor):
        product = dividend / divisor

        await ctx.send(f"{dividend} ÷ {divisor} = {dividend}")


def setup(bot):
    bot.add_cog(SimpleCalculator(bot))
```