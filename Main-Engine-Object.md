Needs review

Creating a game is done by extending the __engine__ object and implementing the members below.


*Required:*
```
virtual void load_menus(void) - Define menus here
virtual void load_systems(void) - Load systems here
virtual void new_game(void) - New game process
virtual void end_game(void) - End game process
```

*Optional:*
```
virtual void on_menu_open(void) - Events when a menu opens
virtual void on_menu_close(void) - Events when a menu closes
virtual void out_of_focus(void) - Events if the game window is clicked out of
virtual void back_in_focus(void) - Events when the game window is brought back into focus
```

<a href="#index">Return to Index</a>
