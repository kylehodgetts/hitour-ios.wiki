# Phone Layout

## Storyboard

![phone storyboard](http://i.imgur.com/h6hZjkZ.png)

## Views

### Feed View

Feed View is the initial view composed of collection cell views that navigate to more detailed information. Each cell shows the title and image of a point. The point will stay locked until it has been successfully scanned.

![iOS feed](http://i.imgur.com/OZ49A1f.png)

### Details View

The details view displays the title, description and image of the point followed by all the content data associated with the point. Each piece of content data has a title, description and either a video, image or just text. The content data items are presented in the order specified on the content management system. Users can easily scroll down to view more content data items.

![details view ios](http://i.imgur.com/y21DcVL.png)

### Scanner View

Scanner View allows users to scan a QR-code or manually input a passphrase. This will unlock the point and display the feed page containing the content for the scanned point.

![scanner iOS](http://i.imgur.com/iD5u31n.jpg)

### Quiz View

Quiz becomes unlocked when all points have been discovered. The user can select their answers to the questions, give a star rating and leave any comments they wish to leave as feedback about the tour. After clicking the Submit Answers button, the quiz answers will be submitted to Content Management System and the user is shown their questions marked, telling them the correct answers if any question was wrong.

![Quiz](https://media.giphy.com/media/kww2CkZNgvpqE/giphy.gif)