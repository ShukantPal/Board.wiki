# Components that make up BoardGame

`BoardGame` is the class from where this library originates. It incorporates multiple components that you should be able to use.

* **Players** - These objects represent all of the entities participating in the game that are allowed to directly change the state of the "board". Each player gets their turn (when `onTurn()` is invoked) which directs them to make their **move**. When that player makes a move, the **PlayerRotator** decides who will get the next turn.

* **Move** - A move stores the change that a player makes on their turn. Your board game is supposed to interpret the effect of a move by the `Board.handle` method.

* **Board** - This object stores the locations of all the live pieces in the game in 2-D space. `Board` is abstract and you will have to make your own version of `Board` to use.

* **GameInputController** - The input controller object is always associated with one game. Each player gets a input-controller object so only they can make a move. The input-controller can also stop the game, store move history, etc.

## Making your own player

For example, if you are making a board game where two human players are playing - you might want to create your `HumanPlayer` like this:

    public class HumanPlayer extends Player {
        private boolean isTurn;

        @Override
        public void onTurn() {
            this.isTurn = true;
        }

        public void deliverHumanInput(Move requestedMove) {
            if (isTurn) {
                super.deliverMove(requestedMove);
                isTurn = false;
            }
        }

        public void initAfterGame() {
            allocatePieces(<YourPlayersPiecesCount>, <player-id>);
        }

    }

Each player has an id. `Player` doesn't expose the id object, although.... To be continued