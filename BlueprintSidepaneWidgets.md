BluePrintSidepaneWidgets
========================

Goal is to allow multiple plugin widgets to be shown at the same time in the
side pane. E.g. I might want to show both the ToC and the AttachmentBrowser
on the right side of the page. Since both are (usually) small they can share
the space and I don't need to switch every time.

As an example look at the Inkscape application which has a sidepane which
essentially packs small dialogs with various tools. The user can reorganize
this pane and the various "dialogs" can be folded into a vertical bar.

This mechanism won't work exactly the same for zim as we have also large sidepane
widgets that have an internal scrollbar, like the pageindex. Mixing an internal
scrollbar with a second scrollbar to scroll multiple widgets won't work.

At first thought it might make sense to keep the current "tabbed" sidepane and
just add a tab "more" where all the small widgets are shown. However this
won't work since all widgets are of variable size. E.g. the ToC may be typically
short, it could be very long for a large page.

Therefore the interface must support splitting the pane between multiple widgets
and allocate the full space of the pane. Widgets will then use there internal
scrollbars to show any content that does not fit.

For the interface the question is how to toggle the widgets in a logical way.
Looking at Inkscape we could make a vertical bar similar to what is used now
when a sidepane is collapsed. When we turn the buttons into toggle buttons we
can show multiple widgets.

The downside is that when we want to switch between e.g. the pageindex and the
tagindex with the full sidepane size for each, which is now one click, you instead
get 2 clicks, first closing one index and then opening the other.

Therefore the mechanism should be something like switching the full view by
default when a widget is selected from the vertical bar. But give each widget
a "pin" button to prevent it from being hidden when another widget is selected.
That way the user has control on what to show and choose between split screen
or not.

To complicate things, there is still the possibility that after pinning multiple
widgets there is simply no space to open a new one. In that case the bottom
pinned widget could be collapsed. When there is again enough space it can appear
again still being pinned.

On the UI design we need to try out whether to always use a vertical bar or
also keep the current tabbed interface, e.g. when there are only two widgets
in the view which are full size. But it is hard to get this right automatically.
Or allow the user to choose in the preference whether he wants a tabbed sidepane
or a flexible one with multiple widgets. Maybe one style for the lefthand pane and
the other for the righthand pane.

Looking at e.g. GEdit, the tabbed interface could also be replaced with a
MenuButton. But that also causes 2 clicks to change views. Another disadvantage
of the menubutton is that if the label for a widget contains info (e.g. "n attachments")
it is not visible. Probably a view switcher is a better choice here.


Notes:
- Changes as described above do not change the plugin interface for adding
  tabs, so can be implemented post zim 1.0.0
- Keep top and bottom panes, but discourage use as default value
- Top and bottom are always "tabbed", not flexible packing
- Try to keep state for hidden widgets as much as possible, hide widget, do not
  destroy it.

Changes Before zim 1.0.0:
- ~~Do change name `add_tab()` method into `add_widget()`~~ - **done**
- ~~Add hint for side panes for vertical or horizontal orientation - e.g. for
  the toolbar in the AttachmentBrowser~~ - **done**
- ~~Some plugins update the tab label with info, e.g. "n attachments", add a
  `set_info()` method for this to allow framework to know whether the label
  is just a title or contains info as well~~ - **done**
- Add an interface on the plugin object to open a preferences & properties dialog
  (let the plugin generate the widget and pack it into a dialog, use same widget
  for preferences dialog) add this on context menu of titlebar of the widget
- Extend documentation

Add documentation:
- Discourage use as top and bottom pane as default value
- Widgets should use the `visible` property to disable expensive updates of the
  widget and add additional logic to restore state - e.g. scroll to right position.
- Do not use `uistate` to restore state when showing a hiden widget, this is
  intended only for restoring state on a new instance and may not give the exact
  same view as a live widget
