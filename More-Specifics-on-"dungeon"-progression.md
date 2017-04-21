Each day of the week will be our games version of a "dungeon". The player progresses linearly through the game tackling each day and monster as they come. The player's crazy project mates keep on messing the code up with anti-patterns and it is our noble hero's duty to fix up their messes.
Features/Themes:

Some days have no monsters...can use these days for attacking old ones or studying



Skill breakdown
     -active and nonactive, combat or noncombat
     -use items always is an ability


Each day is broken up into X hrs.
     -Can tackle previous days problems, lose y hrs in said day (more or less depending on problem)
     -Can study perhaps for user choice amount of time
              -studying can generate new skills
              -and/or increase the power of old skills
              -enough may give the user more room for skills
     -maybe an alternative to studying for fun, not balancing causes problems
             All work and no play makes Jack a dull boy
     -monsters take more hrs to beat as day progression gets further in.
              (day 1, .5hrs, day 180, 20hrs) kinda thing
     sleep deprevation will cause stat penalties
     -

Each day comes with a problem.
    -Programmer has limited skills (solutions to it)
    -If player health hits 0, the player dies, the monster, problem, is stored and get part of it's hp regen'd
              -The player suffers a 5% grade penalty for this
    -If the player knows it won't solve the problem rapidly they can sleep on it, limited number of times 
              -This causes a .5% or 1% grade penalty

study days

Possible "late" days. No penalty for a death or sleep on it, if the player chooses to use one.


Considering:
    -adding an exhaustion counter to allow for more sleep after multiple days of very little sleep












Code struct:

Singleton day object which stores things like curr day and hrs and such.
The day will use a monster factory to create a monster subtype that is randomly chosen.
(perhaps a vect of all monster types stored as strings, the string is read and used as a dependency injection or something to call the proper constructor. The index of the monster is chosen by using a random num gen, thus random monsters are generated. Index's of random generate range possibly limited by day. This will ensure that any problems encountered are solvable by player.)