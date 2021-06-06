## How does extensions works?
Grace loads the extensions automatically at start. In `__main__.py`, the bot gets all acceptable modules in the `extensions` folder by calling `get_extensions` located in `utils/extensions.py` and pass the extensions to the bot's method `load_extensions`. 

## How to add an extensions?
All extensions are located in the `extensions` folder. To add your own extension, add your `extension_name.py` to the `extensions` folder. Call your extension differently from other extension and choose a explicite name for it. For [example](#a-more-realistic-example-for-a-cog), a simple calculator extension could be called `simple calculator`. If your extension needs multiple file to work, add your extension in a folder with named after your extension script name. This folder will  contains all your extension script. 

Note that each extension should have only one cog and one setup function.

## Create your extension's cog.
A cog is a simple [python class](https://docs.python.org/3/tutorial/classes.html) that inherit from the [**commands.Cog**](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html) object of discord.py. 

The class name should be the same as the file name ([example](#examples)). The cog should have a `bot` attribute that is pass to the constructor.

<br></br>
In order for the extension to be loaded, the cog file needs a `setup` function at the end of the script.
```python
def setup(bot):
    bot.add_cog(CogName(bot))
```

## Extension guidelines
- A Cog **must** have it's own file.
- An extension **must** provide a collection of similar commands or functionalities. For example, a math extension shouldn't implement a command unrelated to mathematics. 
- An extension **must** have a `setup` (only one) function or it won't be loaded by the bot.
- Commands **must** have an `help` and `usage`  parameter.
- If your commands risk or have the same names as other command, create a command [group](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html?highlight=group#discord.ext.commands.group).

## Examples
#### A simple generic example of the structure of a cog.
_`cog_name.py`_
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
_`simple_calculator.py`_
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