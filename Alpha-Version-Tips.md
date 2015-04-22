This page is for workarounds, non-obvious features, and hotkeys related to the alpha version.  As the user interface progresses (e.g. if a hotkey becomes accessible in a menu) we will remove items from this page.  The end goal is to make this page completely blank.

* Pressing 'O' will toggle "magnet" mode, where selected vertices will "pull" their surrounding vertices along with them when moving.  +/- will adjust the falloff radius (this is somewhat annoying, since you have to press +/- without releasing the mouse button).
* Pressing 'B' will make selected vertices sharp (break their tangents).  
* Shift-B will make the curves around selected vertices look "less nice".  This is useful for cases where you want a curve to *not* be smooth.  Unfortunately it still produces smooth curves in many cases.
* You can split the screen by pressing "v".  Note that you can't have two canvas editors open at the same time, so make sure to click the menu box on the lower-left of the screen and switch to another editor (e.g. Material, DopeSheet).
* Merge two subwindows by right-clicking on the border between them and selecting "Collapse Areas" from the menu that pops up.  Then, click on the window to delete (a large X should draw over it).

* If you press W, you'll get a handy little menu.  It has these items:
  1. Copy Pose.  For animation; "remembers" the position of *selected* vertices.
  2. Paste Pose.  Pastes stored post from #1.
  3. Toggle Step Mode.  Toggles whether a vertex's keyframes are interpolated using arcs, or just a simple step function.
  4. Connect Handles.  Tie the handles of two curves that share a single vertex together.  This happens automatically.  Note that handles (currently) only show up when vertices belong to more than two curves.
  5. Disconnect Handles.  *Important*: If you are "missing" a handle, #4 has probably mangled it.  This will reset it.
  6. Key Selected.  Inserts a keyframe (note that keyframes are inserted automatically, you typically don't use this).
  7. Key Edges.  Inserts a keyframe for a curve segment's Z-layer (my bad, called it edges).  This *is not inserted automatically.*  

* If you press C, you can select all vertices within a circle.  Expand/contract the circle with +/-.  Right-clicking instead of left-clicking will deselect.
