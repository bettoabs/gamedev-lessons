# UI Toolkit: a child set to Visible shows inside a hidden parent

**Context:** you hide an element with `style.visibility = Hidden` (e.g. a card waiting off-screen to animate in) while
some code also toggles the visibility of one of its children (e.g. swapping a character picture for a pose).

**The insight:** `visibility` is inherited, but only as a default. A child with its own `visibility: Visible` is drawn
even when its parent is Hidden (CSS works the same way). So "un-hiding" a child by setting `Visible` makes it leak out
of any hidden parent, later and far from the code that did it. (`display: none` doesn't behave like this: it hides the
whole subtree.)

**Fix / pattern:**
```csharp
// Hide the child:
child.style.visibility = Visibility.Hidden;
// Show it again: clear the style so it inherits from its parent, never force Visible.
child.style.visibility = StyleKeyword.Null;
```
To hide a parent and everything in it regardless of what children set, use `display: none` (it also removes the
element from layout), or `opacity: 0` on the parent.

**Common mistake:** writing `posed ? Visibility.Hidden : Visibility.Visible` as a toggle. It works in testing, until
the parent is hidden by some other system, and then the child shows on its own, often for only part of an animation, so
the bug looks random ("sometimes the card comes back for a second").
