## How does extensions works?
Grace loads the extensions automatically at start. In `start` (`bot/grace.py`), the bot fetches all modules in the `extensions` package and pass them to the `load_extensions` method. 

## How to add an extension?
All extensions are located in the `extensions` package. To add your own extension, add your `extension_name_cog.py` to the `extensions` folder. Call your extension differently from other extensions and choose an explicite name that represent it's functionality. For [example](#a-more-realistic-example-for-a-cog), a simple calculator extension could be called `simple_calculator`. By convention, we also ask that each extension ends with `_cog`, thus our simply calculator extension would become `simple_extension_cog`. If your extension needs multiple files to work, add your extension in a folder named after your extension, without `_cog` at the end`, (ex. `simple_calculator`).  

### Create a cog.
A cog is a simple [python class](https://docs.python.org/3/tutorial/classes.html) that inherit from the [**commands.Cog**](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html) object of **discord.py**. 

The class name should be the same as the extension name ([example](#examples)). The cog should have a `bot` attribute that is passed to the constructor.

<br></br>
In order for the extension to be loaded, the extension needs a `setup` function at the end of the extension script.
```python
def setup(bot):
    bot.add_cog(ExtensionNameCog(bot))
```

Note that each extension should have only one cog and one setup function.

### Extension guidelines
- A Cog **must** have it's own file.
- An extension **must** provide a collection of similar commands or functionalities. For example, a math extension shouldn't implement a command unrelated to mathematics. 
- An extension **must** have a `setup` (only one) function or it won't be loaded by the bot.
- Commands **must** have an `help` and `usage`  parameter.
- If your commands risk or have the same names as other command, create a command [group](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html?highlight=group#discord.ext.commands.group).

## Examples
#### A simple generic example of the structure of a cog.
_`extension_name_cog.py`_
```python
from discord.ext.commands import Cog, command
        
class ExtensionNameCog(Cog):
    def __init__(self, bot):
        self.bot = bot
        
    @commands.command(help='Explain what is this command', usage='How to use this command')
    async def my_command(self, ctx):
        # do something here


def setup(bot):
    bot.add_cog(ExtensionNameCog(bot))
```

#### A more realistic example for a cog.
_`simple_calculator_cog.py`_
```python
from discord.ext.commands import Cog, command
        

class SimpleCalculatorCog(Cog):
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

        await ctx.send(f"{dividend} ÷ {divisor} = {product}")


def setup(bot):
    bot.add_cog(SimpleCalculatorCog(bot))
```