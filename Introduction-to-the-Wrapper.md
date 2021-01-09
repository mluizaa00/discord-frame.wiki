
***

## Creating your first discord-frame instance!

Creating a instance of the frame is pretty easy! 
There is two required methods:
* onLoad, that you can configurate your Frame.
* Main method, where it will load everything.

Example: 
````
public class ExampleBot extends ClientFrame {

    @Override
    public void onLoad() {
        setToken(getConfig().getString("token"));

        registerEvents(
          new ChannelCreateListener()
        );

        setStatus(OnlineStatus.DO_NOT_DISTURB);
        build();
    }

    public static void main(String[] args) {
        final ExampleBot exampleBot = new ExampleBot();

        exampleBot.onLoad();

        final Frame frame = exampleBot.getFrame();
    }

}


````
