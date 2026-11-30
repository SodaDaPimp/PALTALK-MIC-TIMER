PALTALK MIC TIMER 4.0
Created by SodaDaPimp
Copyright SodaDaPimp 2026
==============================================================

A mic timer and admin helper for Paltalk chat rooms.

## Screenshots

| | |
|---|---|
| ![General settings](screenshots/general-settings.jpg) | ![Time & queue settings](screenshots/time-and-queue.jpg) |
| ![Activity tab](screenshots/activity.jpg) | ![Speakers tab](screenshots/speakers.jpg) |
| ![Soundboard tab](screenshots/soundboard.jpg) | ![!pair settings](screenshots/pair-settings.jpg) |
| ![Time's up settings](screenshots/times-up-settings.jpg) | ![Admins settings](screenshots/admins-settings.jpg) |
| ![Messages settings](screenshots/messages-settings.jpg) | ![Sounds settings](screenshots/sounds-settings.jpg) |
| ![Commands settings](screenshots/commands-settings.jpg) | ![General settings](screenshots/general-settings-2.jpg) |

CONTENTS
  What it does
  What is new in 4.0
  What you need
  Quick start
  What happens during a turn
  The main window
  Settings, one by one
  Admin commands
  Extra chat commands
  Sounds
  Tools tab
  Troubleshooting


WHAT IT DOES
--------------------------------------------------------------

PALTALK MIC TIMER 4.0 keeps a Paltalk voice room fair. It
watches who is on the mic, times each turn, warns people as time
runs out, and dots (restricts) anyone who goes over the limit.
It tells the room why, then takes the dot off a few seconds
later. It also shows the mic queue, plays sound effects (a bell
when time is up, and more), and lets your admins dot and undot
from the chat by typing !dot-nickname and !undot-nickname.

Dotting is Paltalk's Restrict option on a member's right-click
menu; Remove Restrictions undoes it. The timer uses both for
you.

  - Times whoever is on the mic and shows the mic queue.
  - Posts a time check, a final warning and a time's-up message
    in the room.
  - Dots people who go over the limit, explains why in the room,
    then removes the dot.
  - Keeps the mic queue in order and dots anyone who takes the
    mic out of turn, so the next person in line can talk.
  - A Free mic switch turns the timer off for everyone: no time
    limit, no warnings, no dots. With it off, the mic queue is
    strict: only people in the queue may take the mic. Anyone
    who takes it without raising a hand first, or ahead of
    people who are still waiting, is dotted at once and told why
    in the room.
  - Lets admins dot and undot from the chat with !dot-nickname
    and !undot-nickname.
  - Posts a mic check if the person on the mic goes silent.
  - Shows an animated poster card in the banner. Use the
    built-in waving-flag poster, your own picture (a GIF, PNG or
    JPG), or switch it off.
  - Plays sounds on your speakers and, if you set it up, into
    the room. It can even click Paltalk's mic button for you to
    do that.
  - One small program. Nothing to install.


WHAT IS NEW IN 4.0
--------------------------------------------------------------

New in this release

  - Fixed: people dotted by mistake. Before somebody is dotted
    for taking the mic without being in the queue, the timer
    reads the room once more; if the person is already gone it
    was a misread and nobody is dotted. Every queue dot is
    logged with the queue and who was on the mic at that moment.
    If Paltalk's raised-hand flag can't be believed, nobody is
    dotted for not being in the queue until it can. A person who
    raised a hand while away starts a fresh turn.
  - Fixed: a dot that was not taken off. After every undot the
    timer looks at the person's menu again and undots again if
    the dot still shows. It clicks a row in Paltalk's member
    search only when it is that person's whole nickname, and
    leaves a dot an admin made by hand alone.
  - New: personal time limits (Settings > Admins): "BigMike =
    5:00" gives a person their own limit; the warning, bell, dot
    and messages follow it.
  - New: admins who are still timed: they can use !dot-name and
    !undot-name but are timed like everybody else.
  - New: the Dot list: people who stay dotted. The timer dots
    them the moment it sees them undotted, never takes the dot
    off, does not time or announce them, and works in Free mic
    too.
  - New: what to do with somebody who takes the mic without
    being in the queue (Settings > Time & queue): dot them,
    leave them alone (timed like everybody else), or dot them
    but keep timing.
  - New: bold text (Settings > General) and a graffiti banner
    and gritty window.
  - New: error_log.txt. Every problem the program catches and
    carries on from is written, with the time, to error_log.txt
    in the logs folder (Tools > Open logs folder). The same
    problem is written the first three times and then at the
    10th, 100th, 1000th time, so the file stays small. "Tools >
    Run diagnostics" lists the latest ones as well.
  - A missing or damaged config.json can't stop the program any
    more. A missing file is made at once; a damaged one is
    replaced with a fresh one and a copy is kept as
    config.json.damaged-DATE-TIME (the newest five). Admin names
    are saved as you change them and are still there after a
    restart.
  - A busy sound device can't freeze or crash the program. The
    Test and soundboard buttons play on a helper thread, a sound
    that can't play only shows a short message, and the problem
    goes to error_log.txt.
  - If Paltalk is closed, minimised or changes its window, the
    timer says so once, keeps running and says "Reading the room
    again" when Paltalk is back.
  - 500 automated tests, including one for each of the five
    checks (Admin name after a restart, Test Sound, hooking onto
    the room, the timer starting and stopping on the mic,
    Auto-Dot at 00:00).
  - Fixed: the MIC QUEUE now follows moves you make by hand in
    Paltalk. Before, Paltalk showed the new order after you
    moved somebody up, down, to the top or to the bottom, but
    the timer's list kept the old order. Now the timer looks at
    the Mic Queue on the screen every second or two and puts its
    own list in the same order, so its numbers are the same as
    Paltalk's. It reads the small queue number Paltalk draws in
    front of each nickname, because the rows can stay where they
    were for a moment after a move. Paltalk does not let other
    programs read the nicknames in the queue, so the timer
    learns what each nickname looks like; when two or more
    people are in the queue together from the start it uses
    Paltalk's member search once for each of them to learn that
    (you may see the mouse move for a second or two). Keep the
    Paltalk room window open and not covered by another window.
    If the order does not follow, run Tools > Run diagnostics
    and read the "Mic Queue" section (see Troubleshooting).
  - Move people up and down in the Mic Queue. Click a name in
    the MIC QUEUE list, then press Top, Up, Down, Bottom or
    Remove under the list. The timer does it for you through
    Paltalk's own right-click > Mic Queue menu.
  - The timer's queue follows every move. The person you send to
    the top is first in line and is never dotted for taking the
    mic first. Moving somebody from the bottom to #1 is the one
    way to put them first without waiting. Everybody else must
    wait their turn.
  - Remove takes somebody out of the queue. If they then take
    the mic they are dotted, because they are not in the queue.
  - Nobody can talk over a speaker any more. Somebody who takes
    the mic while another person is on it is dotted, even the
    person who is first in line. The dot comes off by itself and
    the room is told who was talking. The timer looks twice,
    half a second apart, so a normal hand-over never gets the
    next speaker dotted.
  - The strict queue rule was checked in every case: somebody
    who takes the mic without being in the queue, or ahead of
    people still waiting, is dotted, also while somebody else is
    talking. The person at #1 or a person you moved to #1 may
    take a free mic, admins are never dotted, and somebody who
    was already on the mic when you pressed Connect is never
    dotted for it.
  - Careful with Paltalk's menu: before the timer clicks
    anything in the Mic Queue menu it checks, from a picture of
    the screen, that it really is that menu. If it is not, it
    clicks nothing and tells you in the Activity tab. It never
    guesses between two people with the same name.
  - The buttons only switch on when they make sense, and the
    help text and tour in the program were brought up to date.
  - Good to know: the timer follows moves you make by hand in
    Paltalk's own Mic Queue from how the queue looks on the
    screen, so keep the Paltalk room window open and not covered
    by another window.
  - The queue work was covered by 439 automated tests, including
    a check of 300 random rooms against an independent copy of
    the queue rules.

Everything new in 4.0

  - An animated poster in the banner: a rounded poster card in
    the top-right corner of the banner plays a waving American
    flag at the GIF's own speed. Click it to skip ahead, or
    switch it off in Settings > General.
  - Your own picture: use a GIF, PNG or JPG as the banner
    poster. Press "Choose your own picture..." in Settings >
    General, or just drag a picture file onto the window. An
    animated GIF plays at its own speed. The card resizes to fit
    your picture, and "Use the built-in poster" puts the
    original back.
  - A gritty window: a brick wall with rusty steel panels, a
    control strip with a live TEST MODE / LIVE badge, a guide
    line that always says what to do next, hard-edged speaker
    cards, buttons and tabs, spray-yellow highlights, and the
    same careful spacing everywhere. It shrinks itself to fit
    small screens and high Windows scaling.
  - A Start tab for new users: five steps that tick themselves
    off, each with a button that does it for you, plus a short
    "How it works" and "Where do I find things?" guide.
  - Settings on six pages: General, Time & queue, Time's up,
    Admins, Messages and Sounds, each in cards with a plain
    explanation. Changes save as you make them; only the text
    boxes use the Save button at the bottom. Nothing is listed
    twice any more: the old "explain why", "say so", "grace
    period" and "read nickname colours" ticks are gone (leave a
    message empty to say nothing, set the grace to 0 for no
    grace, leave the colour list empty to skip colours). Your
    old config.json is converted automatically and keeps working
    the way it did.
  - Sounds go out on your real mic: with Take the mic ticked,
    every warning, bell and soundboard button takes the mic when
    it happens, plays into the room and lets go. Choose click,
    hold or automatic. A sound that is not enabled for the room
    never touches the mic.
  - A strict mic queue: only people in the queue may take the
    mic, one at a time. Anyone who takes it without raising a
    hand first, or while somebody else is talking, is dotted and
    the room is told why. A person who was already on the mic
    when you connected is never dotted for it. There is nothing
    to choose any more: the "No jumping the line" and "Only
    people in the queue" options are gone.
  - Free mic: one switch at the top of Settings > Time & queue
    turns the timer off for everyone: no time limit, no
    warnings, no dots.
  - Queue jumpers are dotted: the timer keeps the mic queue in
    order. Anyone who takes the mic ahead of people still
    waiting is dotted, and the room is told who is next. Admins
    are exempt, and a person who walks away from the front of
    the queue loses their turn after 2 minutes (adjustable). The
    Speakers tab has a new Jumped column.
  - Faster dots: the timer checks the room four times a second,
    a dot goes before anything else, and it no longer waits for
    an undot, a sound or the mic button. The Activity tab shows
    how long each dot took.
  - Shorter messages: every message the timer posts is one short
    line, and the extra thank-you sentence is gone. A message
    you wrote yourself is kept as you wrote it (minus that
    sentence).
  - Built to keep running: a problem inside the program no
    longer takes it down - it is written to crash.log and the
    timer carries on. Only one copy runs at a time, closing the
    window never leaves an invisible copy running, and the timer
    never holds your mic for more than a minute and a half at a
    time, however many sounds pile up.
  - Two new sounds for the final warning: "Tick-tock" (10 or 5
    seconds of a ticking clock that speeds up) and "Horse race
    caller" (hoofbeats, crowd and a spoken race call made with
    Windows' own voice). Pick them in Settings > Sounds or press
    them on the Soundboard.
  - Fewer surprises: a speaker who drops off the mic list while
    a sound plays keeps their timer, and the room is not told
    twice that someone has taken the mic.
  - No false "dot didn't work" warnings: the timer only warns
    when a person is still on the mic list several seconds after
    being dotted. If the dot worked and they left the list, you
    hear nothing. The red bar also clears itself.
  - Dark all the way: every scroll bar matches the window, the
    Speakers and queue tables stay clean and say what they are
    waiting for when they are empty, and the window keeps its
    layout when you drag it to a screen with different Windows
    scaling.
  - One name everywhere: the program, the window, the file
    properties and the exe are all called PALTALK MIC TIMER 4.0
    Created by SodaDaPimp.


WHAT YOU NEED
--------------------------------------------------------------

  - A Windows 10 or 11 PC.
  - The Paltalk desktop app, signed in and with your room open.
  - Admin or owner rights in the room. The timer dots people the
    same way you do (it right-clicks their name in Paltalk), so
    it needs your permissions.


QUICK START
--------------------------------------------------------------

The timer starts in TEST MODE. Nothing is dotted, posted or
clicked while it is on; the Activity tab only shows what the
timer would do. That makes it safe to look around first.

The program opens on the Start tab. It lists five steps, top to
bottom. Each step ticks itself off when it is done, the red one
is what to do next, and every step has a button that does it for
you or takes you to the right page. The line under the banner
always says what to do next, too.

  1. Open Paltalk and join your room as an admin.

  2. Put PALTALK MIC TIMER 4.0 Created by SodaDaPimp.exe in its
     own folder and double-click it. If Windows says "Windows
     protected your PC", click More info, then Run anyway.
     Windows shows this for every new program.

  3. In the timer, pick your room in the Room box at the top
     (click Refresh if it is missing), then click Connect. The
     timer posts one line in the room to say it is connected.
     The dot beside the room box turns green when it can read
     the room.

  4. Optional: change the time limit on Settings > Time & queue
     (the default is 2 minutes).

  5. Open Settings > Admins. Type your own nickname and your
     admins' nicknames, one per line, spelled exactly as Paltalk
     shows them. Press Save at the bottom of the window.

  6. Let someone take the mic and watch the Activity tab. With
     TEST MODE on it says things like "Would post: ..." and
     "Would dot ...".

  7. When you are happy, press Go live on the Start tab, or
     untick TEST MODE on Settings > General. The timer is now
     live.

  8. To stop, click Disconnect or close the window. It removes
     any dot it is still holding and posts that it has
     disconnected.

Want to practise without a real room? Choose "Practice room (no
Paltalk needed)" in the Room box and click Connect. A Practice
window opens: pick a pretend person and press "Take mic". Set
the time limit to 30 seconds to watch the whole cycle quickly.

The timer saves your settings in config.json, its logs in a logs
folder and your own sounds in a sounds folder. All three are
created next to the .exe, which is why it should live in its own
folder. A fourth file, still_dotted.json, only appears while the
timer has a dot it could not take off yet, and the timer deletes
it once the dot is off.


WHAT HAPPENS DURING A TURN
--------------------------------------------------------------

This is the default behaviour with a 2-minute limit. Every time
and message below can be changed in Settings.

    0:00             : Someone takes the mic. Their timer
                       starts, and the room reads: "Sam has the
                       mic. Time limit: 2 minutes." (You hear a
                       soft pop.) If you set "Announce a new
                       speaker after" to a number of seconds,
                       the room hears it after that wait, which
                       stops quick taps from filling the chat.
    0:30, 1:00, 1:30 : A time check: "1 minute 30 seconds left
                       for Sam."
    1:50             : The final warning: "10 seconds left -
                       please wrap up." (Three quick beeps.)
    2:00             : Time is up. The bell rings. The room
                       reads: "Sam, time is up. Release the mic
                       or you will be dotted in 5 seconds."
    2:05             : Still talking? The timer dots Sam, plays
                       a double ding, and tells the room why:
                       "Sam was dotted for going over the
                       2-minute limit. Raise your hand to get
                       back in line."
    2:10             : The dot comes off by itself and the room
                       reads: "Sam, your dot has been removed."
                       (A chime.) Sam can raise a hand to get
                       back in the queue.

  - Grace period set to 0? The bell and the dot both happen at
    2:00, with no warning message in between.
  - Admins and untimed colours are never timed or dotted. Their
    card turns grey and says "timer paused".
  - Anyone who takes the mic out of turn is dotted: somebody who
    was not in the queue, who skipped ahead of people still
    waiting, or who took the mic while another person was
    talking (see "The mic queue" below).
  - A short blip off the mic does not end a turn. If someone
    drops off and is back within a few seconds, their timer
    simply continues.
  - A dot given with !dot-name stays on until an admin types
    !undot-name.
  - Silent mic? If exactly one person is on the mic and nothing
    has been heard for 15 seconds, the timer posts "Sam, no
    audio detected - please check your mic." and plays a buzzer.
  - When it connects and when it disconnects, the timer posts a
    one-line credit message: "<room> Mic Timer Connected.
    Created By SodaDaPimp" and "<room> Mic Timer Disconnected
    From The Room." (<room> is whatever is in the Room box). That
    is built in and cannot be switched off.


THE MAIN WINDOW
--------------------------------------------------------------

The window has the same layout all the time: a banner at the
top, a control strip with a guide line under it, the speakers on
the left and six tabs on the right. The brick wall behind
everything is only decoration.

Top and left

    Banner and poster          : The graffiti banner
                                 ("Mainstream Politics Hot
                                 Topics Debate Chat Central",
                                 sprayed on a brick wall under a
                                 strip of caution tape), and in
                                 the top right a little animated
                                 poster card. The built-in
                                 poster is a waving American
                                 flag that plays at its own
                                 speed; an animated GIF of your
                                 own does too. Click it to jump
                                 to the next picture. You can
                                 switch it off or use your own
                                 picture (see "Using your own
                                 picture" below).
    Room box, Refresh, Connect : Pick your Paltalk room and
                                 connect. The button becomes
                                 Disconnect while connected.
    Status dot and words       : Green = connected and reading
                                 the room. Amber or red =
                                 connected but it cannot read
                                 the room (see Troubleshooting).
                                 Grey = not connected.
    TEST MODE / LIVE badge     : The round badge at the right of
                                 the control strip. Amber TEST
                                 MODE = practice, nothing is
                                 really dotted or posted. Green
                                 LIVE = the timer is really
                                 acting. Click it to go to the
                                 switch on Settings > General.
    Guide line                 : The one line under the control
                                 strip that tells you the single
                                 next thing to do, for example
                                 "Pick your room above and press
                                 Connect". It turns amber or
                                 green when something needs
                                 attention or all is well.
    Red bar                    : A problem that needs your
                                 attention. Click it to dismiss
                                 it, or leave it - it clears by
                                 itself after about 25 seconds.
                                 Everything is also kept in the
                                 activity log.
    ON THE MIC                 : One card per person on the mic:
                                 their name, how long they have
                                 talked, and a progress bar.
                                 Green = within the limit. Amber
                                 = almost out of time. Red =
                                 over the limit or dotted. Grey
                                 = timer paused (an admin or an
                                 untimed colour). When nobody is
                                 on the mic it says so.
    Pink line                  : Appears under the cards while a
                                 dot is on and counts down to
                                 when it comes off.
    MIC QUEUE                  : Everyone with a hand up, in
                                 order, with how long they have
                                 waited. Click a name, then use
                                 the buttons under the list:
                                 Top, Up, Down, Bottom or Remove
                                 (see "Moving people in the mic
                                 queue" below).
    Bottom line                : A summary of the current setup:
                                 how many people are in the
                                 room, the limit, grace period
                                 and the dead air check.

The six tabs

    Start      : The five-step checklist for new users, plus a
                 short "How it works" and a "Where do I find
                 things?" guide. Come back to it any time.
    Activity   : A colour-coded log of everything the timer sees
                 and does. Blue = mic events, purple = queue,
                 amber = warnings, pink = actions such as dots
                 and mic clicks, green = messages it posted, red
                 = problems. The same log is saved in the logs
                 folder, one file per day.
    Speakers   : Statistics since the timer started: turns
                 taken, total talk time, longest turn, and how
                 often each person was warned, dotted or jumped
                 the mic queue. Clear stats resets them.
    Soundboard : Buttons for every built-in sound and every .wav
                 file in your sounds folder. See Sounds below.
    Settings   : Every option, on six pages: General, Time &
                 queue, Time's up, Admins, Messages and Sounds.
                 Explained one by one below.
    Tools      : Five numbered cards that check the timer works
                 with your copy of Paltalk, and the buttons to
                 send us a report if something does not. See
                 Tools tab below.

Using your own picture

The banner poster can be a picture of your own: a GIF (animated
or not), a PNG or a JPG (also called JPEG, the kind a phone
camera makes). An animated GIF plays at its own speed: each
frame stays up for exactly the time the GIF gives it, the same
as in a web browser, so a quick cartoon-style GIF animates
smoothly and a slow slideshow-style GIF (a picture every second
or more) slides gently from one picture to the next. A PNG or
JPG is one still picture. Tall, square and wide pictures all
fit. Only an extremely tall or wide one is trimmed a little at
the edges. The card makes itself bigger or smaller to fit your
picture.

  1. Open Settings > General, find the "This window" card and
     make sure Show the poster in the banner is ticked.

  2. Press Choose your own picture... and pick a .gif, .png,
     .jpg or .jpeg file. (Quicker: drag a picture file from a
     folder and drop it onto the timer window.)

  3. That is it. The banner starts showing it right away, and
     the line under the button says "Using your own picture:
     <file name>".

  4. To go back, press Use the built-in poster.

  - The timer keeps its own copy of your picture as
    my_poster.gif, my_poster.png or my_poster.jpg next to the
    .exe (only one at a time), so you can move or delete the
    original. It remembers your choice the next time you start.
  - The timer looks at what is "inside" the file, not at its
    name, so a PNG that somebody named .jpg still works. Files
    can be up to 25 MB.
  - If the file cannot be used the timer tells you why in plain
    words and keeps the picture you had.
  - JPG: normal, progressive and grayscale JPGs work, and a
    phone photo that is stored sideways is turned the right way
    up automatically. Print-style CMYK JPGs and very rare kinds
    (arithmetic or 12-bit) are refused: re-save the picture as
    an ordinary JPG.
  - PNG: every kind works, including see-through ones (the
    see-through part shows the banner colour behind the card).
  - Big pictures (more than 30 megapixels) are refused; anything
    over 1600 pixels on its longest side is shrunk when it is
    loaded, because the card is small.
  - If your picture file goes missing or breaks, the timer falls
    back to the built-in poster and writes a warning in
    Activity.
  - Speed: the timer follows the timing stored inside the GIF. A
    GIF that says 0 or 0.01 seconds per picture is shown at 0.1
    seconds, which is what web browsers do. If a GIF looks too
    fast or slow, it was made that way - re-save it at the speed
    you want in a GIF editor.
  - It only moves while the window is showing, and holds still
    if Windows is set not to show animations (Settings >
    Accessibility > Visual effects).


SETTINGS, ONE BY ONE
--------------------------------------------------------------

The Settings tab has a row of six small tabs across the top of
it: General, Time & queue, Time's up, Admins, Messages and
Sounds. Everything saves the moment you change it, except the
text boxes: the Admins lists, the personal time limits, the Dot
list, the Name colours and the Room messages. After typing in
those, press the Save button in the bar at the bottom of the
Settings page (it says "You have changes that are not saved yet"
until you do). The +/- buttons next to a number change it by a
fixed step; you can also type a number.

General

  TEST MODE (practice) - nothing is really dotted, posted or clicked   [default: On]
      While ticked, nothing is really dotted, posted in the room
      or clicked. The Activity tab shows what the timer would
      have done. Untick it to go live. The Tools tab buttons and
      the queue buttons under the MIC QUEUE list ignore this
      switch on purpose and act for real.

  Keep this window on top of other windows   [default: Off]
      Keeps the timer window above other windows.

  Bold text in this window (applies when the program starts)   [default: Off]
      Draws every word in the window in bold, which is easier to
      read. It takes effect the next time you start the program.
      (This is the timer's own window. The words the timer posts
      in the room are shown by Paltalk in the font Paltalk uses
      for chat.)

  Show the poster in the banner   [default: Off]
      Shows the poster in the top-right corner of the banner. Off
      by default, so a fresh install shows nothing there - no
      built-in flag - until you add your own picture (see "Using
      your own picture" above) or tick this and press "Use the
      built-in poster". It only moves while the window is
      showing, and holds still if Windows is set not to show
      animations (Settings > Accessibility > Visual effects).

  Choose your own picture...   [default: -]
      Opens a file box. Pick a .gif, .png or .jpg picture and it
      becomes the banner poster at once (an animated GIF plays
      at its own speed). You can also drag a picture file onto
      the window. See "Using your own picture" above.

  Use the built-in poster   [default: -]
      Goes back to the waving flag that comes with the program.
      The line under the two buttons says which poster is in
      use.

  Open config.json   [default: -]
      Opens the settings file (in the "Advanced" card). Close
      the program before you edit it by hand.

Time & queue

Free mic card (the master switch):

  Turn the timer off for everyone (free mic)   [default: Off]
      Everybody may talk on the mic for as long as they like: no
      time limit, no warnings, no auto-dot, no silent-mic check
      and no queue rules. The MIC QUEUE list still shows who is
      waiting, and admins can still type !dot-name and
      !undot-name (if that is ticked on the Admins page). The
      badge at the top shows FREE MIC while it is on. Untick it
      to turn the timer and the queue back on.

Time limit card (only used while Free mic is off):

  Mic time limit (seconds)   [default: 120]
      How long one turn may last. 120 = 2 minutes, 180 = 3
      minutes. The figure beside the box shows it as
      minutes:seconds.

  Final warning - seconds before the limit   [default: 10]
      Posts the final-warning message and plays the
      final-warning sound this many seconds before time is up. 0
      = no final warning.

  Time check - post the time left every (seconds)   [default: 30]
      How often the room is told how much time is left, for
      example "1 minute left for Sam". 0 = no time checks. A
      check is skipped if it would land on top of the final
      warning.

  Announce a new speaker after (seconds)   [default: 0]
      Posts "Sam has the mic. Time limit: 2 minutes." the moment
      the timer sees someone on the mic (0). Raise it to wait
      until they have held the mic that long, so quick taps do
      not fill the chat. Letting go for longer than the resume
      window and taking the mic again always starts a fresh,
      full-length turn, and the room is told again: a short blip
      (shorter than the resume window) is not a new turn at all,
      so it is not announced twice.

The mic queue card. There is one rule and no choices to make:
while the timer is on, only people in the queue may take the mic
(the details are under "The mic queue" below). One setting:

  Next in line has to take an empty mic within (seconds)   [default: 120]
      If the person at the front of the queue leaves an empty
      mic alone for this long (120 = 2 minutes), the mic is open
      to everyone else. This stops someone who walked away from
      getting everybody dotted. 0 = the front of the line never
      loses their turn.

Somebody takes the mic out of turn (still the mic queue card).
One choice covers both ways of doing that: taking the mic
without having raised a hand at all, and raising a hand but then
taking the mic ahead of somebody else who is still waiting:

  Dot them   [default: On]
      The default, and the way it has always worked. They are
      dotted at once and the dot comes off after the usual
      delay.

  Leave them alone - they talk, and are timed like everybody else   [default: Off]
      Nobody is dotted for this. The Activity tab still notes
      "NOT IN QUEUE ... Not dotted" or "QUEUE JUMP ... Not
      dotted", and the person is timed like anybody else: warned,
      rung and dotted at the limit.

This choice never applies to somebody who takes the mic while
another person is already talking - that is always dotted,
whichever you pick.

Time's up

The dot card:

  Dot people who go over the limit (auto-dot)   [default: On]
      A dot (restriction) takes the person off the mic. Untick
      it and people who go over the time limit only get the
      warning and the bell; they are not dotted. The mic queue
      rule (Settings > Time & queue) still dots people who break
      it.

  Grace period after the bell (seconds)   [default: 5]
      The bell rings at the limit and the person has this long
      to let go before the dot. 0 = no grace: the bell and the
      dot happen the instant time is up.

  Remove the dot - seconds after the explanation   [default: 5]
      How long the dot stays on after the explanation is posted.
      A dot an admin gave with !dot-name is not removed
      automatically.

What the room is told when someone is dotted, and when the dot
comes off, is written on the Messages page. Leave a message
empty and nothing is said.

Silent mic (dead air) card:

  Post a mic check when the person on the mic is silent   [default: On]
      Catches someone who holds the mic but says nothing. The
      timer measures how loud the sound playing on this PC is;
      it records nothing. It only checks while exactly one
      person is on the mic, and music or a video playing on your
      PC counts as sound.

  Silence before the mic check (seconds)   [default: 15]
      How long it must be quiet before the mic check is posted.

Admins

  Let admins type !dot-name and !undot-name in the room   [default: On]
      See Admin commands below. Only people on the Admins list
      can use them.

  Admins (one nickname per line)   [default: Empty]
      Your own nickname and every admin's, spelled exactly as
      Paltalk shows it. The timer never times or dots an admin,
      and admins can use the commands. Click Save after changing
      the list.

  Admins who are still timed (one nickname per line)   [default: Empty]
      People who may type !dot-nickname and !undot-nickname like
      the admins above, but who are timed like everybody else:
      warned, rung and dotted at the limit. A name in both lists
      counts as an admin. Click Save.

  Personal time limits (one person per line)   [default: Empty]
      Give somebody a longer or a shorter turn than the others.
      Type the nickname, an equals sign and the time: "BigMike =
      5:00", "Sam = 90" or "Kim = 3 min" (10 seconds to 2
      hours). Their warning, bell and dot follow their own
      limit, the room messages say their limit, and their
      speaker card shows "personal limit". Lines the timer can't
      read are listed in Activity and left out. Admins are never
      timed, so a limit for an admin does nothing. Click Save.

  Keep the people on the Dot list dotted   [default: On]
      The switch for the Dot list below. Untick it to keep the
      list but stop using it.

  The Dot list (one nickname per line)   [default: Empty]
      People who stay dotted. Whenever the timer sees one of
      them on the mic or with a hand up and not dotted, it dots
      them at once, so they never disturb the room, and it never
      takes that dot off. They are not timed and no mic
      announcement is made for them. If an admin takes a Dot
      list person's dot off by hand with !undot-nickname, the
      timer leaves them alone until an admin dots them again
      with !dot-nickname (or the timer is closed). Taking a name
      off the list does not remove the dot: undot them yourself.
      It also works while Free mic is on. Click Save.

  Name colours with no time limit   [default: Empty]
      Colours separated by commas, for example "orange, purple".
      Anyone whose nickname is one of those colours is never
      timed. Empty = nobody is skipped by colour. It can tell
      apart: black, blue, green, orange, purple, red, pink,
      yellow.

Messages

Master switch card:

  Post the timer's messages in the room   [default: On]
      The master switch for everything the timer says in the
      chat. Unticked, the timer stays silent in the room but
      still times people, rings sounds and dots. The Activity
      tab shows what it would have said. The words of each
      message are on the Messages page.

  Post in big, bold-looking letters in the room   [default: On]
      Asks Paltalk's own text box to make the posted line bold
      and red before it is sent, the same way this program's own
      Activity log is coloured. The words are never changed -
      only sometimes how they are sent. Whether the room actually
      sees it bold and red, or plain, depends on Paltalk, not this
      program; there is nothing to set up either way, and it is
      never garbled.

The messages card:

The exact words the timer posts. Edit them freely. Leave a box
empty and that message is never posted. Put these placeholders
in a message and the timer fills them in:

    {name}        : the person's nickname
    {left}        : seconds left, as a number
    {left_text}   : time left in words, e.g. 1 minute 30 seconds
    {limit}       : the limit as minutes:seconds, e.g. 2:00
    {limit_text}  : the limit as an adjective, e.g. 2-minute
    {limit_words} : the limit in words, e.g. 2 minutes
    {talked}      : how long the person talked
    {grace}       : the grace seconds
    {undot_in}    : seconds until the dot comes off
    {admin}       : the admin who typed a command
    {action}      : dotted or undotted
    {next}        : the person next in line (used in the two
                    queue messages)
    {speaker}     : the person who was talking (used in the
                    message about taking the mic while somebody
                    was talking)

And when each message is posted:

  - Someone took the mic
      As soon as the timer sees them on the mic, or after the
      announce delay in Settings > Time & queue if you set one.

  - Who's next in line
      Right after "Someone took the mic", and again right after
      somebody is dotted (or time's up with no dot) for going
      over the limit, naming whoever is first in the queue and
      warning that jumping the line gets you dotted. Only posted
      while Free mic is off and somebody is actually waiting;
      nobody waiting = nothing is said.

  - Time check
      Every few seconds while they talk (Settings > Time &
      queue).

  - Final warning
      Shortly before the limit (Settings > Time & queue).

  - Time is up - grace period
      At the limit, when the grace period is more than 0
      seconds.

  - Time is up - no dot
      At the limit, only when auto-dot is off or the dot could
      not be done.

  - After a dot - why
      After someone is dotted for going over the limit. Empty =
      say nothing.

  - After the dot is removed
      When the dot comes off. Empty = say nothing.

  - Took the mic while somebody was talking
      Right after somebody is dotted for taking the mic while
      another person was on it, whether they were in the queue
      or not. {speaker} is the person who was talking.

  - Someone jumped the queue
      Right after somebody who was in the queue, but behind
      others, is dotted for taking a free mic first. {next} is
      the person who was next in line.

  - Took the mic without being in the queue
      Right after somebody who was not in the queue at all is
      dotted for taking a free mic. {next} is the person who was
      next in line, if anybody was waiting.

  - A Dot list person was dotted
      When the timer dots somebody on the Dot list. Empty by
      default, so nothing is said and the room is not disturbed.

  - Silent mic
      When the dead air check finds a silent mic.

  - An admin dotted someone
      After a successful !dot-name.

  - An admin removed a dot
      After a successful !undot-name.

  - A command could not be done
      When a !dot-name or !undot-name failed.

  - A non-admin typed a command
      As a reply to someone who is not on the Admins list.

Reset messages puts every message back to its default words.
Open config.json opens the settings file.

Sounds

Sounds card:

  Sounds ON   [default: On]
      Untick to silence everything: the timer's sounds and the
      soundboard.

  Volume (0 - 100)   [default: 80]
      How loud the sounds are.

  Send the room's sound through   [default: Same as my speakers]
      Which audio output carries the sounds meant for the room.
      Leave it alone unless you use a virtual audio cable. See
      Sounds below.

Take the mic to play sounds card:

These settings let the timer click Paltalk's mic button so the
room really hears your sounds. How it works and how to set it up
is explained in full under "Playing sounds on your mic" below.

  Take the mic automatically to play sounds into the room   [default: Off]
      The timer clicks Paltalk's mic button, plays the sound
      into the room, then lets go. Only sounds whose Room (mic)
      box is ticked in Settings > Sounds use it. It never clicks
      anything in TEST MODE.

  Play each sound the moment it happens   [default: On]
      Ticked: each sound takes the mic as it happens, even while
      someone is talking. Unticked: the timer only takes the mic
      when nobody is on it, so the room hears the sounds at the
      end of a turn.

  How should the timer press Paltalk's mic button?   [default: Automatic]
      Click once to talk, click again to let go (Lock Mic), Hold
      the button down while the sound plays (Push To Talk), or
      Automatic (hold a Push To Talk button, click a Lock Mic
      button).

  Delay before the sound starts (milliseconds)   [default: 1200]
      How long to wait after clicking the mic before the sound
      starts. Raise it if the very start of a sound is cut off.

  Give up on a sound if the mic stays busy (seconds)   [default: 12]
      How long a sound may wait for its turn on the mic before
      it is skipped.

Which sound plays for which event card:

One row per event. Speakers = you hear it on this PC. Room (mic)
= the room hears it. Pick which sound plays with the Sound
button and press Test to hear it.

    Someone takes the mic          : Default sound: Pop;
                                     Speakers: Yes; Room (mic):
                                     No
    Final warning (time almost up) : Default sound: Heads-up
                                     beeps; Speakers: Yes; Room
                                     (mic): Yes
    Time's up (limit reached)      : Default sound: Bell;
                                     Speakers: Yes; Room (mic):
                                     Yes
    Someone gets red-dotted        : Default sound: Double ding;
                                     Speakers: Yes; Room (mic):
                                     Yes
    Dot removed                    : Default sound: Chime;
                                     Speakers: Yes; Room (mic):
                                     No
    Dead air (mic open, no sound)  : Default sound: Buzzer;
                                     Speakers: Yes; Room (mic):
                                     No

The built-in sounds are Bell, Double ding, Chime, Heads-up
beeps, Fanfare, Air horn, Buzzer, Pop, Tick-tock 10 sec,
Tick-tock 5 sec and Horse race caller. The program makes them
itself; there is nothing to download. You can also pick any .wav
file from your sounds folder.

Tick-tock and the horse race caller

Both are made for the Final warning (the last seconds before the
limit), but you can give them to any event. Open Settings >
Sounds, press the Sound button on the "Final warning" row and
choose one. Press Test to hear it. They are also on the
Soundboard tab.

  - Tick-tock 10 sec / 5 sec: a wall clock ticking and tocking,
    speeding up toward the end. It lasts 10 (or 5) seconds, so
    match it to "Final warning - seconds before the limit" in
    Settings > Time & queue: with the default of 10 seconds, the
    clock finishes just as time is up. It is an original ticking
    sound, not a recording of any TV show.
  - Horse race caller: a bugle, galloping hooves that speed up,
    a crowd that builds, a bell at the wire, and an announcer
    shouting "They're turning for home! Down the stretch they
    come!" over the top. It lasts about 10 seconds.
  - Where the announcer's voice comes from: Windows reads the
    race call aloud with its own built-in text-to-speech voice.
    The timer asks for it once, in the background (a few
    seconds), the first time you use the Horse race caller, and
    saves it in your sounds folder as "Race caller voice
    only.wav". After that it is instant. It is a computer voice,
    not a real person.
  - Want a real announcer? Record or download your own race call
    (a plain .wav, up to 30 seconds) and save it in the sounds
    folder with exactly that name, "Race caller voice only.wav",
    replacing the one Windows made. The Horse race caller then
    uses your recording. Press Reload sounds on the Soundboard
    tab.
  - If Windows cannot make the voice, Activity says why once,
    and the Horse race caller plays without the voice (the
    hoofbeats, crowd and bell are still there). Reload sounds
    tries again.
  - In the room: tick Room (mic) for the event, as for any sound
    (see Settings > Sounds). The race lasts about 10 seconds, so
    the timer holds your mic that long when "Take the mic" is
    on.


THE MIC QUEUE AND QUEUE JUMPERS
--------------------------------------------------------------

The MIC QUEUE list in the timer is numbered 1, 2, 3... in the
order hands went up, the same order as Paltalk's Mic Queue. The
rule is strict and always on while the timer is on: only people
in the queue may take the mic, in order, and nobody may take it
while somebody else is talking. Whoever takes the mic without
being in the queue, ahead of people who are still waiting, or
while another person is on the mic is dotted, and the room is
told why. That includes the person who is first in line: if Sam
is talking and Bob, who is #1, grabs the mic anyway, Bob is
dotted, the dot comes off by itself a few seconds later, and the
room hears who he talked over. People must raise their hand
first and wait until the speaker has finished. The only way to
the front without waiting is for you to move them there with the
Top or Up button (see "Moving people in the mic queue" below).

  - The dot comes off after the "Remove the dot" delay (Settings
    > Time's up). The person raises their hand again to go to
    the back of the line.
  - The Jumped column on the Speakers tab counts how often each
    person took the mic out of turn (ahead of the queue, without
    being in it, or over a speaker).
  - Nothing is dotted in TEST MODE or while Free mic is on.
  - Try it safely: open the Practice room. Raise hands for Alice
    and then BigMike (a few seconds apart), then press "Take
    mic" for Carmen_77. Untick TEST MODE first to see her really
    dotted; the transcript then shows the message naming who is
    next. With TEST MODE on, the Activity tab says "Would dot
    Carmen_77".

Moving people in the mic queue

You can reorder the queue, and take people out of it, from the
timer instead of in Paltalk. Click a name in the MIC QUEUE list,
then press one of the buttons under it:

    Top    : Moves them to the front of the line (#1).
    Up     : Moves them one place nearer the front.
    Down   : Moves them one place further back.
    Bottom : Moves them to the back of the line.
    Remove : Takes them out of the Mic Queue. The timer asks
             "Really take ... out of the Mic Queue in Paltalk?"
             first (the practice room does not ask). Paltalk
             takes them out of its queue; they raise their hand
             again to go to the back of the line. (If Paltalk
             keeps showing their hand for a while, the timer
             leaves them out of its own queue until the hand is
             down, for ten seconds at most.)

  - How it works: the timer finds the person by typing their
    nickname in Paltalk's member search, right-clicks them,
    opens Mic Queue in the menu and clicks the same entry you
    would click by hand ("Move up", "Move down", "Move to top",
    "Move to bottom" or "Remove from Mic Queue"). Paltalk hides
    these menus from other programs, so they are read from a
    picture of the screen. The sub-menu is only clicked if the
    picture shows exactly the five entries it expects, so a
    wrong menu can never take somebody out of the queue by
    accident. You must be allowed to move people in the Mic
    Queue (an admin or the owner), and the Paltalk room window
    must be open (the timer brings it to the front).
  - The timer's own queue follows. The strict queue rule goes by
    the order of the queue, so when you move somebody the timer
    moves them too. Move somebody to the top and they may take
    the mic without being dotted; the person who used to be
    first is now behind them, and is dotted if they take the mic
    first. A hand that goes up later still goes to the back,
    behind everybody, also behind a person you moved to the
    bottom.
  - Top and Up are greyed out for the first person, Down and
    Bottom for the last. All five are greyed out until you are
    connected and have chosen somebody. The chosen name stays
    chosen when it moves, so you can press "Up" again and again.
  - Moves you make by hand in Paltalk are followed too. Say the
    timer has Sam at #1 and you move Jo to the top in Paltalk's
    own Mic Queue: Paltalk shows Jo first, and a second or two
    later so does the timer, so Jo may take the mic without
    being dotted and Sam is dotted if he takes it first. The
    timer looks at the Mic Queue on the screen every second or
    two. The small number in front of each nickname is Paltalk's
    real place in line, and the rows themselves can be drawn in
    a different order for a while after a move (for example
    after "Move to top" the numbers change at once while the
    rows stay where they were), so the timer reads those numbers
    from the screen and puts its list in that order; only if the
    numbers can't be read does it go by where the rows are
    drawn. Paltalk does not let other programs read the
    nicknames in it, so the timer learns what each nickname
    looks like (a small picture of the letters) and tells the
    rows apart that way. It learns a nickname when the person is
    alone in the queue, or when everybody else in the queue is
    already known, or, if two or more people are in the queue
    together from the start, by using Paltalk's member search
    once for each of them (it types the nickname, takes a
    picture of the one row that is left and closes the search
    again; you may see the mouse move for a second or two, like
    when it dots somebody). It never guesses: if it can't be
    sure whose row is whose, it leaves the order as it is. What
    the screen shows is the final word on the order. For all
    this the Paltalk room window must be open and not covered by
    another window. Nothing is clicked or moved for the moves
    themselves. (Paltalk also writes a line in the room chat for
    every move, "Sam moved Jo up in the Mic queue". On the
    Paltalk we tested those lines can't be read by other
    programs, but if they ever can, the timer uses them too;
    something a person types in the chat is never taken for
    one.)
  - They act for real, also in TEST MODE (like the Tools
    buttons), because moving somebody is something you chose to
    do. In the Practice room they only change the order inside
    the timer, and "Remove" lowers the pretend hand.
  - If a button says it didn't work, the Activity tab says why,
    in plain words: "the right-click menu didn't show up",
    "their right-click menu has no Mic Queue entry - are they
    still in the queue?", "that sub-menu doesn't look like
    Paltalk's Mic Queue menu", "2 people match 'Bob' - type the
    full nickname", and so on. When a menu could not be read, a
    picture of it is saved in the logs folder
    (menu_queue_...png): send it with your bug report. Nothing
    is clicked in a menu the timer does not recognise.
  - If the member search can't be used, the timer clicks the
    person by their place in the queue as shown on the screen,
    but only when the screen shows as many people as the timer
    has in its queue.

Who gets dotted, and who does not

Only people in the queue, in order. There is nothing to choose:
the old "No jumping the line" and "Only people in the queue"
options are gone, and the one rule that stayed is the strict
one. (If you want nobody dotted at all, use the Free mic switch
at the top of Settings > Time & queue: it turns the whole timer
off.)

  - Somebody who is not in the queue takes the mic
      Dots them at once (unless you chose another option on
      Settings > Time & queue), even when nobody is talking and
      nobody is waiting. Just before the dot the timer reads the
      room once more: if the person has already gone, it was a
      misread of Paltalk's list and nobody is dotted. The room
      is told why, and who is next if somebody was waiting. The
      Activity tab lists the queue and who was on the mic at
      that moment, so a wrong dot can always be understood
      afterwards.

  - Paltalk's list of raised hands cannot be believed
      If Paltalk's own "asking for mic" flag says yes for
      everybody, the timer stops using it and nobody is dotted
      for not being in the queue until it is sorted out (the
      Activity tab says so, once). It tries the flag again after
      about 45 seconds.

  - Somebody was dotted for being on the Dot list
      Dotted when first seen, never undotted by the timer, never
      timed (see Settings > Admins).

  - Somebody who is #3 in the queue takes the mic while #1 and
    #2 are still waiting
      Dots them: they jumped the line. #1 is named as next.

  - The person at #1 takes the mic and nobody is talking
      Nothing. That is their turn.

  - Sam is talking and somebody from the queue, even #1, takes
    the mic
      Dots them, about half a second later: nobody may talk over
      a speaker. The room is told who was talking: "Bob was
      dotted for taking the mic while Sam was talking. Raise
      your hand and wait your turn." The dot comes off by
      itself. Bob's hand went down when he took the mic, so he
      raises it again and goes to the back of the line.

  - Sam is talking and somebody who is not in the queue, or #3
    ahead of #1 and #2, takes the mic
      Dots them at once, and the room is told who was talking,
      the same way.

  - Sam finishes and #1 takes the mic a moment later, or in the
    same look at the room
      Nothing. The timer looks again half a second after
      somebody takes a mic over a speaker, and if the speaker
      has gone by then it was a hand-over, so the new speaker is
      left alone.

  - Sam has run out of time and was dotted, then #1 takes the
    mic
      Nothing. Sam has been silenced, so #1 is not interrupting
      him.

  - Sam is over his time but still in the grace period and
    talking, and #1 takes the mic
      Dots #1. Sam is still talking; nobody takes the mic from
      him except the timer.

  - Somebody takes the mic while an admin is talking
      Dots them. An admin who is talking is not to be
      interrupted either.

  - You (the account that runs the timer) are talking and
    somebody takes the mic
      Dots them. You are a person like anybody else. The timer
      only leaves its own account out for the few seconds it is
      holding the mic itself to play a sound.

  - An admin takes the mic while somebody is talking
      Never dotted. The Activity tab notes it.

  - Somebody was already on the mic when you clicked Connect
      Never dotted for that, and two people who were both on the
      mic then do not get each other dotted. Anybody who takes
      the mic after that while they are still talking is dotted.

  - #1 and #2 both take a mic in the very same moment
      Nothing. The timer cannot tell who was first. If #2 takes
      the mic after #1 is already talking, #2 is dotted.

  - Two people raised their hands at the very same moment
      Nothing. Nobody can tell who was first.

  - Somebody was in the queue but gave up their place, and later
    takes the mic
      Dots them: they are not in the queue any more.

  - The person who took the mic is an admin or an untimed colour
      Never dotted. The Activity tab notes it.

  - #1 leaves an empty mic alone for 2 minutes
      #1 loses their turn at the front, so someone who walked
      away cannot get everyone else dotted.

  - The dot could not be done
      The timer tries again quickly, eight times, then says so
      in the Activity tab so you can dot them by hand.

  - A person is "in the queue" while their hand is up, and for a
    few seconds after they lower it, because Paltalk can drop
    the hand a moment before it shows them on the mic.
  - Fast: the timer looks at the room four times a second, and
    the dot goes first. A dot never waits for an undot, for a
    sound that is playing, or for the mic button you are
    holding. The Activity tab shows how long it took: "Sam was
    dotted 0.9s after taking the mic."
  - A name colour can only be read when exactly one person is on
    the mic, so the untimed-colour exemption cannot protect
    someone who takes the mic while another person is talking.
    Add trusted people to the Admins list (Settings > Admins).
  - Closing the timer, or choosing a different room, removes
    every dot it was holding.
  - Try it first with TEST MODE ticked and watch the Activity
    tab. In a room where Paltalk puts someone on the mic in the
    same second they raise a hand, the timer may not have seen
    the hand yet and will dot them. If that happens a lot, put
    those people on the Admins list or use Free mic.


ADMIN COMMANDS
--------------------------------------------------------------

People on the Admins list (and the "Admins who are still timed"
list) can type these in the room:

    !dot-nickname   : Dots that person.
    !undot-nickname : Removes the dot.

Example: !dot-BigMike

  - The command must be the whole message. A sentence that only
    mentions !dot is ignored.
  - A dot given by command stays until an admin removes it.
  - Admins cannot be dotted by command.
  - A person on the "Admins who are still timed" list can use
    both commands, but is timed like everybody else.
  - Anyone who is not on either list gets a short reply saying
    only admins can use the commands.
  - The commands work in TEST MODE too, but only pretend:
    Activity shows what would have happened.

Anyone in the room, not only admins, can also type:

    !rules : Posts your room rules (Settings > Messages > "Room
              rules (!rules)"). Edit that box to your own words.
              Empty = the command does nothing. However many
              people ask at once, it posts at most once every
              few seconds, so it can't flood the room.


EXTRA CHAT COMMANDS (Settings > Commands)
--------------------------------------------------------------

Twenty more commands, each with its own row on Settings >
Commands: an On tick to turn that one command off without
touching the others, and an "Admin only" tick - untick it to
let everyone in the room use that command, not just admins.
The defaults are shown below.

A name you give a command (for !cut, !pass, !bump, !swap, !pair,
!cooldown) can have spaces or an underscore in it, exactly as
Paltalk shows it, for example "!bump Digital Gangster" or "!pair
Digital Gangster Soda Da Pimp 45". The timer matches it against
everybody it already knows - whoever is on the mic, waiting in
the queue, or has spoken before - longest name first, so it is
never confused about where one name ends and the next begins.
This only works for someone the timer has already seen once; a
name it has never seen yet is read as a single word.

    !cut name [reason]            [Admin only]
    !cut 50
        Dots whoever you name at once (no reason given), or
        posts the reason and gives them 5 seconds to wrap up.
        !cut 50 cuts the current speaker's remaining time by
        that percent right now (1-99).

    !pass name                    [Everyone]
        The person speaking (or an admin) sends their turn
        straight to someone else, who goes to the front of the
        line.

    !freeze  /  !unfreeze         [Admin only]
        Pauses every running turn's clock (for applause, a mod
        announcement, ...); !unfreeze starts it again from
        where it left off.

    !boost 15  /  !dock 15        [Admin only]
        Adds (!boost) or takes away (!dock) seconds from
        whoever is on the mic right now, on the spot. Leave out
        the number for the default of 15 seconds (1-120).

    !clock                        [Everyone]
        Posts exactly how long is left for whoever is on the
        mic, or the average turn length so far if nobody is.

    !mode debate|story|rapid|chill   [Admin only]
        Changes the mic limit, final warning and time-check
        interval all at once, for every turn from now on:
          debate = 3:00 limit, warn at 20s left, check every 30s
          story  = 5:00 limit, warn at 30s left, check every 60s
          rapid  = 1:00 limit, warn at 10s left, check every 15s
          chill  = 10:00 limit, warn at 60s left, check every 120s
        Clears any !vibe scaling and any !topic time limit still
        pinned from earlier, so the new mode actually takes
        effect right away instead of being silently overridden.

    !grace 90                     [Admin only]
        Sets how long the front of the line may leave an empty
        mic before it opens to everyone else (same number as
        Settings > Time & queue). Leave out the number to hear
        the current setting.

    !bump name                    [Admin only]
        Moves somebody to #1 in the timer's own queue (it does
        not touch Paltalk's own Mic Queue order the way the
        Up/Top buttons do).

    !swap name1 name2             [Admin only]
        Swaps two people's places in the timer's own queue.
        Both must currently be waiting in the queue.

    !hold  /  !back               [Everyone]
        Lets someone step out of the queue for a moment and
        reclaim their exact place later with !back.

    !snipe                        [Everyone]
        A trusted regular (the snipe list, Settings > Commands)
        jumps to the front once per connection for a quick
        30-second turn.

    !pair name1 name2 [sec]       [Admin only]
        Two people take turns automatically: whoever is
        speaking is cut at the limit (default 30 seconds, or
        whatever number you give) and the other is moved to the
        front. !pair with no names turns it off.

    !gong                         [Everyone]
        5 different people typing !gong within 10 seconds cuts
        whoever is currently on the mic.

    !encore                       [Everyone]
        3 different people typing !encore within 5 seconds of a
        turn ending gives that person 60 extra seconds the next
        time they are back on the mic.

    !vibe chill|hype|heated       [Everyone]
        Scales the mic limit relative to whatever !mode is
        currently active: chill = x1.3, hype = unchanged,
        heated = x0.7. Also clears any !topic time limit still
        pinned from earlier, for the same reason as !mode.

    !bet 45                       [Everyone]
        Guess how many seconds the current speaker will hold
        the mic; the closest guess is named when they finish.

    !auto-trim on|off             [Admin only]
        While on, shortens every new turn by 20 seconds whenever
        8 or more people are waiting in the queue, and back to
        normal once the line is short again. Leave out on/off to
        just flip whatever it currently is.

    !cooldown name 5              [Admin only]
        Nobody named may take the mic again for this many
        minutes (default 5) - they are dotted at once if they
        try. The timer must already know the name (see above),
        so this is meant for someone who has just come off the
        mic, not a total stranger typed in cold.

    !topic text [sec]             [Admin only]
        Pins a topic that is posted with every new speaker,
        optionally with its own time limit (10 seconds minimum).
        !topic with nothing after it clears both the topic and
        its time limit.

    !recap                        [Everyone]
        Posts how many turns there have been, the average
        length, who was cut fastest, and who earned the most
        encores.


SOUNDS
--------------------------------------------------------------

What you hear and what the room hears

You always hear the sounds on your own speakers. The room only
hears a sound if it reaches Paltalk's microphone. There are
three ways to do that, from easiest to best:

    A. Speakers            : What you do: Leave "Send the room's
                             sound through" on "Same as my
                             speakers" and tick Room (mic) for
                             the events you want.; The catch:
                             The room only hears it if your
                             microphone picks it up, so use
                             speakers, not headphones. The sound
                             quality is poor.
    B. Virtual audio cable : What you do: Install a free cable
                             such as VB-CABLE (vb-audio.com).
                             Settings > Sounds: choose "CABLE
                             Input". In Paltalk's audio settings
                             set the microphone to "CABLE
                             Output". So the room still hears
                             you, open Windows Sound settings >
                             Recording > your real microphone >
                             Properties > Listen > tick "Listen
                             to this device" and play it through
                             "CABLE Input".; The catch: A
                             one-time setup and a PC restart
                             after installing the cable. The
                             sound is clean.
    C. Take the mic        : What you do: Add the "Take the mic
                             to play sounds" card (Settings >
                             Sounds) to A or B so the timer also
                             holds Paltalk's mic while the sound
                             plays.; The catch: It handles
                             "pressing the mic" only. The sound
                             still has to reach Paltalk's
                             microphone through A or B.

Nothing is ever sent into the room while TEST MODE is on. You
still hear the sound on your speakers.

Playing sounds on your mic

Paltalk only sends sound while you hold the mic. With Take the
mic ticked (Settings > Sounds), every sound whose Room (mic) box
is ticked in Settings > Sounds, plus soundboard buttons with
Room (mic) ticked, goes into the room like this:

  1. The timer presses Paltalk's mic button (your mouse moves,
     as when it dots someone).

  2. After a short delay (Settings: "Delay before the sound
     starts") it plays the sound into the room.

  3. It lets go of the mic and checks that you are really off
     it.

A sound whose Room (mic) box is unticked never touches the mic.
It plays on your speakers if Speakers is ticked, and nothing
plays at all if both boxes are unticked or "Sounds ON" is
unticked.

When it takes the mic

The setting Play each sound the moment it happens (Settings >
Sounds) decides this.

    If ticked (default) : Each sound takes the mic as it
                          happens: the final warning at 10
                          seconds left, the bell at time's up,
                          the double ding when someone is
                          dotted. This happens even while the
                          speaker is still talking. Whether
                          Paltalk lets the room hear you over
                          them is Paltalk's rule, not the
                          timer's. If the mic list never shows
                          you, the timer plays the sound anyway
                          and says so in Activity.
    If unticked         : The timer only takes the mic when
                          nobody is on it. The final warning is
                          skipped (the speaker is still talking)
                          and the bell and double ding wait
                          until the speaker has been dotted, so
                          the room hears them just after the
                          dot. Your own speakers always ring at
                          once.

Click, hold or automatic?

Paltalk's mic button comes in two kinds. This is how the timer
presses each one:

    Push To Talk : You talk only while the button is held. The
                   timer holds the left mouse button on it while
                   the sound plays, then lets go. Keep your hand
                   off the mouse for those few seconds. If the
                   pointer leaves the button, Paltalk stops
                   sending. The timer never holds it longer than
                   30 seconds and lets go if you disconnect or
                   close it.
    Lock Mic     : One click opens the mic and keeps it open.
                   The timer clicks it to start. To let go it
                   clicks again; if the mic is still open it
                   taps the Ctrl key (Paltalk's way to release a
                   locked mic) and tries once more. If it is
                   still open it tells you in Activity so you
                   can click it yourself.

The little arrow beside Paltalk's mic button switches Paltalk
between Push To Talk and Lock Mic. Choose Automatic if you are
not sure: the timer works out which one your room shows. Push To
Talk is the more dependable, because letting go is just
releasing the mouse button.

Good to know

  - It does nothing until you tick it, and nothing in TEST MODE.
    In test mode Activity says "Would take the mic to play the
    ... sound".
  - If clicking the mic does not put you on the mic list, the
    timer clicks only once, writes a warning in Activity and
    stops trying for 30 seconds.
  - A dot needs the mouse, so it waits until a held Push To Talk
    button has been let go (a second or two). An admin's !dot
    command in the chat lets go early instead.
  - With auto-dot off the speaker keeps the mic, so with "Play
    each sound the moment it happens" unticked the room's bell
    waits and is dropped after the "give up" seconds.
  - Paltalk is not built to be clicked by other programs. The
    mic button is found by its class, its name, or its place
    beside the chat box. If a Paltalk update moves things
    around, use Tools > Teach it the mic button.

The Soundboard tab and your own sounds

  - Every built-in sound and every .wav file in the sounds
    folder is a button. Click one to play it.
  - Tick My speakers and/or Room (mic) to choose where a click
    plays. STOP cuts off every sound that is playing.
  - To add your own: click Open sounds folder, copy in plain
    .wav files (up to 30 seconds each), then click Reload
    sounds. Each file becomes a button.
  - To use one for a timer event, pick it in Settings > Sounds.
  - If a file cannot be used, Activity says why and the built-in
    sound plays instead.


TOOLS TAB
--------------------------------------------------------------

Connect to your room first. These buttons check that the timer
works with your copy of Paltalk.

    Read the room now        : Reads Paltalk's member list once.
                               Activity then shows who is on the
                               mic and who has a hand up.
                               Nothing is changed in the room.
    Send                     : Posts the line in the box next to
                               it in the room right now. It
                               posts for real, even in TEST
                               MODE.
    Dot / Undot              : Really dots or undots the
                               nickname you typed, even in TEST
                               MODE. Try it on a friend. Keep
                               the Paltalk room window visible;
                               your mouse moves for a second or
                               two.
    Test the mic             : Grabs Paltalk's mic button, plays
                               the time-up sound into the room
                               and lets go. Do it while nobody
                               is talking.
    Find the mic button      : Lists the buttons it can see
                               beside the chat box and which one
                               it would click.
    Teach it the mic button  : If it cannot find the button:
                               press this, then hold the mouse
                               still over Paltalk's mic button
                               for 2 seconds. It remembers the
                               spot, measured from the window's
                               bottom-right corner, so resizing
                               Paltalk is fine.
    Forget the taught spot   : Goes back to finding the mic
                               button by itself.
    Run diagnostics          : Saves a report of what this copy
                               of Paltalk shows the timer.
    Inspect Paltalk          : Right-clicks a name, opens the
                               member search and saves what
                               Paltalk showed (text and
                               pictures).
    Capture right-click menu : Right-click a nickname in Paltalk
                               within 10 seconds and it records
                               the menu.
    Show chat it can read    : Prints the last few chat lines
                               the timer can see in Activity.
    Open logs folder         : Opens the folder where the daily
                               logs and the reports above are
                               saved.


TROUBLESHOOTING
--------------------------------------------------------------

No Paltalk rooms found

Join the room in Paltalk first, then click Refresh. If Paltalk
was started as administrator, right-click the timer and choose
"Run as administrator" too.

Nothing shows under ON THE MIC, or the status dot is not green

Open Tools and click Read the room now. If it reports a problem,
click Run diagnostics.

Someone took the mic out of turn and was not dotted

  - Is TEST MODE ticked (Settings > General)? The Activity tab
    then says "Would dot ..." and nobody is really dotted.
  - Is Free mic ticked on Settings > Time & queue (the badge at
    the top says FREE MIC)? Then the timer is off and nobody is
    dotted. The first line in the Activity tab when the timer
    starts says whether the queue is being enforced.
  - Is the person on your Admins list, or an untimed name
    colour? Admins are never dotted. The Activity tab says "Not
    dotted: they are an admin or untimed". A name colour only
    counts when the person is alone on the mic.
  - Was the person already on the mic when you clicked Connect?
    They are never dotted for that.
  - Look in the Activity tab right after it happened. A line
    starting NOT IN QUEUE (took the mic without raising a hand)
    or QUEUE JUMP (was in the queue, but behind others) means
    the timer saw it and tried to dot. A line saying "can't tell
    who was first" means two people raised their hands at the
    same moment, or were already in the queue when you clicked
    Connect. A line saying "had already let a free mic go by"
    means the front of the line left a free mic alone longer
    than the time in Settings > Time & queue.
  - If you see no line at all, the timer did not see the person:
    check that the ON THE MIC list in the timer window shows
    them. If the MIC QUEUE list is empty while Paltalk's Mic
    Queue is not, run Tools > Run diagnostics while two people
    are in the queue, and include the file in your bug report.
  - If it says "Couldn't dot ...", the dot itself failed (see
    "It does not dot anyone" below). You must be an admin or the
    owner of the room.

Someone was dotted for taking the mic out of turn and should not have been

  - Check the Activity tab. The line starting "NOT IN QUEUE" or
    "QUEUE JUMP" says who was next in line. The person's hand
    must have been up before they took the mic: if Paltalk gave
    them the mic within a second of the hand going up, the timer
    may not have seen the hand yet.
  - The timer learns the queue by watching hands go up. People
    who were already in the queue when you clicked Connect count
    as equal: they are never judged against each other. It
    cannot know their real order.
  - Add trusted people to the Admins list (Settings > Admins).
    Admins are never dotted.
  - To switch the timer and the queue off for a while, tick Free
    mic at the top of Settings > Time & queue. To be more
    patient with someone at the front who is slow to take the
    mic, raise "Next in line has to take an empty mic within
    (seconds)".
  - To take a dot off early, type !undot-nickname as an admin,
    or remove it by hand in Paltalk.

Somebody was dotted for talking over a speaker who had already finished

  - Find the line in the Activity tab: "INTERRUPTION: Bob took
    the mic while Sam was talking - they were #1 in the queue."
    It names who the timer thought was talking. The speaker has
    to be on Paltalk's mic list at two looks in a row, half a
    second apart, for the dot.
  - If Paltalk keeps showing somebody on the mic list after they
    have stopped (a stale entry), everybody who takes the mic
    while that entry is still there is dotted. Ask that person
    to take the mic and release it again, or leave and come
    back.
  - A person is not counted as talking once they have been
    dotted. The timer account itself is never counted while it
    plays a sound into the room.
  - Two people who take a mic in the very same moment are not
    judged against each other (the timer can't tell who was
    first). If you want several people on mics at once for a
    while, switch on Free mic (Settings > Time & queue): the
    timer then does nothing at all, no times and no dots.

A button under the MIC QUEUE list did not work

  - Read the red line in the Activity tab ("Mic queue - Move up
    Sam: FAILED - ..."). It names the problem.
  - Make sure the Paltalk room window is open and that you are
    an admin or the owner, so Paltalk's right-click menu has Mic
    Queue in it. Try it by hand once: right-click somebody in
    the Mic Queue and look for "Mic Queue" in the menu.
  - "N people match 'Bob' - type the full nickname": the member
    search finds nicknames by the letters in them, so two people
    in the queue whose nicknames both contain the same letters
    ("Bob" and "Bobby") can't be told apart. Move one of them by
    hand in Paltalk instead.
  - If it says "doesn't look like Paltalk's Mic Queue menu" or
    "no Mic Queue entry", send the picture saved in the logs
    folder (menu_queue_...png) with your report. If your Windows
    screen scaling is unusual, the picture shows what the timer
    saw.
  - Moved somebody by hand in Paltalk and the MIC QUEUE list did
    not follow? Give it a second or two first: the screen has to
    show the new order twice before the timer believes it. Then
    check that the Paltalk room window is open and not covered
    by another window (the timer looks at the queue on the
    screen), and that the Mic Queue in Paltalk shows the same
    people as the timer's list. The Activity tab says "The timer
    can't tell Paltalk's mic queue order from the screen right
    now: ..." with the reason when it stays stuck, and "Learning
    what the nicknames in the Mic Queue look like" when it is
    using the member search to learn them. If it still does not
    follow, run Tools > Run diagnostics and read the "Mic Queue"
    section: "Queue on the screen" says whether the order was
    told by Paltalk's queue numbers or by where the rows are
    drawn, and lists the rows it found (with "closest known
    look" showing which learned nickname each row looks like)
    and whether each can be read ("ink" is the share of the
    picture that is letters; "not usable" means the row is
    covered or blank), "Nicknames the timer can tell apart" says
    how many it has learned, and "Last time the member search
    was used" says how that went. Send that file with your
    report. Also see "Moving people in the mic queue" above.

The timer notices people a few seconds late

  - Look in the Activity tab for "Paltalk is slow to answer:
    reading the room took ...s". It says how long Paltalk took
    to answer the timer, in seconds, split into the room list
    and the chat. Under 0.3 seconds each is normal.
  - Every dot's line ends with "[1.4s: window 0.1, find 0.6,
    menu 0.3, read 0.1, click 0.3]": the time in total and where
    it went. A big "find" means Paltalk's window is slow to
    describe itself; a big "menu" means its right-click menu is
    slow to open. Send me those lines if a dot is slow.
  - How long after the person grabbed the mic it was dotted is
    in the line "Sam was dotted 0.9s after taking the mic."
  - Paltalk itself can be the slow part: it may take a moment
    after somebody clicks the mic before its own list shows them
    on it, and a timer cannot know that. Close the other room
    windows you are not using and keep Paltalk's window open
    (not minimized).
  - The room is looked at four times a second
    ("poll_interval_ms" in config.json, 250). Lowering it
    further does not help when Paltalk takes longer than that to
    answer.

It does not dot anyone

  - Untick TEST MODE (Settings > General).
  - Make sure you are an admin or the owner of the room.
  - Keep the Paltalk room window visible on screen, not
    minimised.
  - Is the person on your Admins list? Admins are never dotted.
  - Open Tools > Inspect Paltalk and send the files it saves in
    the logs folder.

A dot did not come off

  - The timer keeps trying: a few quick tries, then every 20
    seconds, then once a minute, for up to 30 minutes. The
    Activity tab shows each try. After the 4th failed try it
    raises a red alert, "Couldn't remove ...'s dot yet - the
    timer keeps trying", and if it gives up after 30 minutes it
    says "please undot them by hand".
  - Keep the Paltalk room window visible and not covered by
    other windows, and do not leave the mic button held down:
    the timer needs the mouse for a second or two.
  - If the person left the room, the timer looks for them once a
    minute and takes the dot off if they come back.
  - You closed the timer, or it closed, while somebody was
    dotted. Closing the timer takes every dot off first. If one
    could not be taken off (or the program was killed), the
    timer remembers who it was in still_dotted.json and takes
    that dot off, quietly, the next time you connect to the same
    room. A note older than 12 hours is ignored.
  - To take a dot off right now, type !undot-nickname as an
    admin, use "Undot" on the Tools tab, or remove it by hand in
    Paltalk.

!dot or !undot is ignored

The person typing it must be on the Admins list, spelled exactly
as in Paltalk, and you must have clicked Save after changing the
list. The command must also be the whole message.

I hear no sounds

  - Settings > Sounds: "Sounds ON" is ticked and the volume is
    above 0.
  - Settings > Sounds: Speakers is ticked for that event. Click
    Test.
  - Check your Windows volume and that the right speakers are
    the Windows default.

The room does not hear the sounds

  - Settings > Sounds: tick Room (mic) for that event.
  - Untick TEST MODE. Nothing goes into the room in test mode.
  - Set up the audio path (way A or B under Sounds), and either
    be sending your microphone in Paltalk or tick Take the mic.

Take the mic does not click the mic

  - Untick TEST MODE. While it is on, Activity only says "Would
    take the mic ...".
  - Settings > Sounds: Room (mic) must be ticked for that event,
    and Sounds ON must be ticked.
  - If sounds only play at the end of a turn, tick "Play each
    sound the moment it happens". Activity says "Skipped the ...
    sound on the mic - the mic was busy" when a sound had to be
    dropped.
  - Pick the mic style that matches your Paltalk (click, hold or
    automatic).
  - Keep the Paltalk room window visible, not minimised.
  - Tools > Find the mic button. If it says none found, click
    Teach it the mic button and hold the mouse still over
    Paltalk's mic button for 2 seconds.
  - Tools > Test the mic (when the mic is free) shows in
    Activity exactly which step failed.

The horse race caller has no voice

  - The voice is made the first time the sound is used, in the
    background. Wait a few seconds and play it again. Activity
    says "The horse race caller's voice is ready" when it is.
  - If Activity says "Couldn't make the horse race caller's
    voice", it gives the reason (for example Windows has no
    speech voice installed, or PowerShell is blocked on your
    PC). Fix that and press Reload sounds on the Soundboard tab
    to try again.
  - You can always put your own recording in the sounds folder
    as "Race caller voice only.wav".

My .wav file is not in the list

Put it in the sounds folder and click Reload sounds on the
Soundboard tab. Use plain .wav files up to 30 seconds.

Things to know while it runs

  - Keep the Paltalk room window open and not covered by other
    windows. The timer right-clicks names in it to dot people.
  - When it dots or undots someone, your mouse moves by itself
    for a second or two. Let it finish.

The program closed by itself, or a window looks wrong

The timer catches unexpected problems and keeps running. It
writes each one, with the time, to crash.log in the logs folder
(Tools > Open logs folder). If it has to stop, it first shows a
box that says what failed and where (press Ctrl+C to copy the
box's text) and writes the same details to crash.log. The file
startup.log in the same folder lists every step of the latest
start, so when the program opens and closes at once, its last
line shows how far it got. (Keep mt_symbols.txt, which Build
EXE.bat writes next to the program, together with the .exe: it
lets the box name the function that failed.) If someone was
dotted at that moment, the timer takes their dot off the next
time you connect to that room (see "A dot did not come off"
above); to do it sooner, take it off by hand in Paltalk.
Problems the program caught and carried on from (Paltalk not
answering, a sound that wouldn't play, a setting that couldn't
be saved...) are written with the time to error_log.txt in the
same folder; open it first if something misbehaves. Please send
crash.log, startup.log and error_log.txt to SodaDaPimp.

A second copy does not open

Only one copy of the timer can run from the same folder, because
two copies would fight over the same room and dot people twice.
Starting it again just brings the running window to the front.
If you cannot see it, look for it in the taskbar. If the program
says it is already running but cannot find its window, open Task
Manager (Ctrl+Shift+Esc), end every PALTALK MIC TIMER entry and
start it again.

Building it yourself stops with "cannot find ... default-manifest.o"

This happens when the C++ compiler (MinGW) is installed in a
folder with a space in its name, for example C:\Users\Your
Name\... GCC passes the path of its default-manifest.o to the
linker without quotes, so the linker reads it as two files.
Build EXE.bat works around it by itself: it builds with a copy
of GCC's settings that leaves out that one step (the program's
own manifest is still built in). If it still fails on your PC,
install MinGW-w64 into a folder without a space (for example
C:\mingw64) and run Build EXE.bat again.

Still stuck

Open Tools, click Run diagnostics, and send the report plus the
newest file from the logs folder to SodaDaPimp.

--------------------------------------------------------------

PALTALK MIC TIMER 4.0 - created and coded in C++ by SodaDaPimp.
Copyright SodaDaPimp 2026.
This is an independent tool. It is not made by, endorsed by or
affiliated with Paltalk.
