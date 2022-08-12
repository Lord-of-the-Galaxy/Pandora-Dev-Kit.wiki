Over the course of this tutorial, you will learn about the basic features of the API and understand the simple mining agent supplied with the dev-kit (v1.0). You will need to have [downloaded and installed the dev-kit](https://github.com/Lord-of-the-Galaxy/Pandora-Dev-Kit/wiki#downloading-and-installing), and [verified that it works properly](https://github.com/Lord-of-the-Galaxy/Pandora-Dev-Kit/wiki#using-the-dev-kit).  

# Basic Structure of the Code

The `player.py` file contains a basic mining agent via a class named `Player`. It is required to inherit from `Agent`, and implement a constructor and a `move` method. Your own agents must also be present in a file named `player.py`, and include a class named `Player` that inherits from `Agent`. This `Player` class forms the main component of your agent.

## The Constructor

The constructor for the `Player` class must have a positional argument `player` (which is `1` if your agent will be player 1 and `2` if your agent will be player 2 for the game), along with any subset of the following keyword-only arguments:
* `game_params`: This is an instance of the `GameParams` class, which gives you all the necessary information about the (current instance) of the game. You are recommended to check out the class definition in `params.py` for more details.
* `time_limits`: This is an instance of the `TimeLimits` class, which gives important information about the time limits for your agent, including the total time (`TimeLimits.MAIN`) and increment (`TimeLimits.INCREMENT`), similar to [chess](https://en.wikipedia.org/wiki/Time_control#Chess).
* `map_w`: The width of the game map (an integer).
* `map_h`: The height of the game map (an integer).
* `game_map`: The initial state of the game's map. The game map is a 2D [`numpy`](https://numpy.org/) array of size `(map_w, map_h)` (with `dtype=object`). Each element of the array corresponds to a single tile in the game map, and is either `None` or has type `Entity` or `ResourceDeposit`. We will go over the game map in greater detail later.  
Other keyword-only arguments may be added later, so ensure that you have a `**kwargs` as well to capture those parameters that you don't use.  
  
The supplied agent simply stores the game parameters, time limits, and map width and height for later use. It also creates a few variables to store information regarding the "goals" system, and the pathfinding. We will explain this later.

## The `move` Function

The `move` function has exactly 4 parameters (not including `self`):
1. `time`: The move number (an integer).
2. `game_map`: The game map again, which we shall go over later.
3. `p1_inv`: The inventory for player 1. We will go over the `Inventory` class later.
4. `p2_inv`: The inventory for player 2.


## The `close` Function

The `close` function is optional and takes no parameters. This is called after the end of the game and should be used to safely close any resources your agent consumes. The supplied agent uses it to print out some debug information, but this is not the intended purpose of `close` as anything printed by your agent is simply discarded.


# A Very Simple Agent

This first agent does almost nothing, but will get your started and teach you about the fundamentals of building an agent. We will go over the supplied agent after this one.

## The Code

```py
class Player(Agent):
    def __init__(self, player: int, **kwargs):
        super().__init__(player, **kwargs)

    def move(self, time: int, game_map: npt.NDArray[object], p1_inv: Inventory, p2_inv: Inventory) -> list[Action]:
        moves: dict[int, Action] = {}  # maps ids to actions
        p_inv = p1_inv if self.player == 1 else p2_inv
        d1: Direction = Direction.RIGHT if self.player == 1 else Direction.LEFT
        d2: Direction = Direction.RIGHT if self.player == 2 else Direction.LEFT

        miners = p_inv.miners  # get a list of all miners
        if len(miners) == 0:
            return []
        m = miners[0]  # get the first miner
        d = d1 if len(m.cargo) < m.cargo_space else d2
        rp = m.pos + d.vec  # get the position of the miner's next tile
        if isinstance(game_map[rp], ResourceDeposit):
            moves[m.id] = Action(m).mine(d)  # mine
        elif isinstance(game_map[m.pos], Base) and len(m.cargo) == m.cargo_space:
            moves[m.id] = Action(m).cargo([])  # if the miner is at a base, deposit its cargo
        else:
            moves[m.id] = Action(m).move(d)  # move the miner
        return list(moves.values())

```

## Understanding the Code

The constructor for this simple agent does nothing except pass on the parameters to the `Agent` class. Note that the `Agent` class already stores the which player the agent is in `Agent.player`, so you can access it with `self.player` in `Player` without setting it yourself.  

The `move` function does very little. First, it creates a `moves` dictionary mapping `Entity` IDs to `Action`s.  

The `Entity` class is the base class for all the player (or enemy) controllable objects on the game map. The concrete subclasses of this type include both the ship types (`Miner` and `Fighter`) and both the main building types (`Base` and `Turret`).  

The `Action` class is what will be used to specify an action for the entities that the player owns. Its constructor takes the `Entity` itself as the sole argument. It then supplies various functions that allow you to command the entity to take various actions.  

The next line gets the player's inventory, after which we have basic direction determination logic to ensure the miners move towards the center to find resources and back to the base to deposit them. We then fetch the list of player-owned miners, and find the first one (if it exists). If the player owns no miners, we simply do nothing on the turn.  

Once we have a miner, we determine if it needs to mine or deposit resources. Accordingly, we either mine resources (with `Action.mine`), deposit resources (with `Action.cargo`) or move in the required direction (with `Action.move`). We hope that this section of the code is mostly self-explanatory.