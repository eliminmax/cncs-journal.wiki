> ***NOTE:** There are plenty of in-depth guides to the useradd and passwd commands on the internet, such as [this one on useradd](https://www.computerhope.com/unix/useradd.htm), and [this one on passwd](https://www.computerhope.com/unix/upasswor.htm), both from [Computer Hope](https://www.computerhope.com/). This is just a quick overview of how to use them in some very straightforward cases.*

To add a user through the command line, use the `useradd` command.

As an example, run this command (as root) to add a user called **eli**, with a base directory of **/home/eli/**, and set that user to be a member of the group **wheel**: `useradd -d /home/eli -G wheel -m eli`.

Breaking the options used here down:
* `-d /home/eli`: set the home directory to the desired directory
* `-G wheel`: adds the new user to the group **wheel**.
* `-m`: creates the home directory if it doesn't already exist.

To set the password for the new user, use the `passwd` command.

If you are creating an account for your own personal use, as root, run `passwd <username>`, and enter the new password.

If you are creating an account for someone else, and setting up a temporary password, instead run `passwd -e <username`. This will force the user to change their password the next time that they log in.