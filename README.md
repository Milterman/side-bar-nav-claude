# side-bar-nav-claude
adobe side bar nav tracking claude version


Part 1: Data elements

Go to your property, then Data Elements, then Add Data Element. Repeat for each one below. Build these first, because the rule references them.

A. Sidebar Link ID

What it does: Captures a language-independent identifier for the sidebar item that was clicked (for example CommunityPageLink_/claim-history). It reads the data-id attribute from the link's parent element. For the Resources links (Wellness, Mental health, Nutrition), where href is just #, it still returns the identifier. It stays the same when the user switches to French, so your reports don't split. This is the value for "what sidebar item did they click."

Name: Sidebar Link ID
Extension: Core. Data Element Type: Custom Code.
Click Open Editor and paste:
js
var el = event && event.element;
if (!el) { return undefined; }
var item = el.closest('[data-id]');
return item ? item.getAttribute('data-id') : el.getAttribute('href');
Storage Duration: None.
Save.

B. Sidebar Link Text (optional)

What it does: Captures the visible label of the clicked link (for example "Claim history"). It's easier to read than the Link ID, but it changes with the FR toggle. Use it only if you want a readable value alongside the ID.

Name: Sidebar Link Text
Type: Custom Code.
js
return event && event.element ? event.element.textContent.trim() : undefined;
Storage Duration: None. Save.

C. Sidebar Parent Section

What it does: Captures which sidebar section the clicked link sits under (Benefits, Savings, Info centre, Resources). For top-level links with no section (Overview, Make a claim, Contributions, Options for you), it returns "Top level". It gives context to the item that was clicked.

Name: Sidebar Parent Section
Type: Custom Code.
js
var el = event && event.element;
if (!el) { return undefined; }
var s = el.closest('section.clims-vertical-nav-section-collapse');
var label = s && s.querySelector('button.section-control span');
return label ? label.textContent.trim() : 'Top level';
Storage Duration: None. Save.

D. Click Page Name

What it does: Captures the pageName of the page the user was on when they clicked the sidebar item. It's evaluated at click time, so it reflects the source page, not the destination. This is the value for "what page did they click the nav on."

If your page view rule already uses a data element for pageName, skip this and reuse that one so the click value matches your page view values exactly.
Otherwise: Name Click Page Name, Type Custom Code:
js
var p = window.location.pathname.replace(/^\/s\//, '').replace(/\/$/, '');
return 'canadalife:' + (p || 'home');
Storage Duration: None. Save.

E. Sidebar Page + Item (optional)

What it does: Combines the source page and the clicked item into one value (for example canadalife:benefits/claim-history | CommunityPageLink_/your-portfolio). This gives you a ready-made "item clicked on page X" report without needing a breakdown in Workspace.

Name: Sidebar Page + Item
Type: Custom Code.
js
return _satellite.getVar('Click Page Name') + ' | ' + _satellite.getVar('Sidebar Link ID');
Storage Duration: None. Save.
Part 2: Click rule

Go to Rules, then Add Rule. Name it Sidebar Nav Click.

Event

Under Events, click Add.
Extension: Core. Event Type: Click.
Select Elements matching the CSS selector and enter #ims-navigation a.slds-nav-vertical__action.
Open the advanced options and enable Run this rule for elements matched by bubbling.
Keep changes.

Action 1: Set Variables

Under Actions, click Add.
Extension: Adobe Analytics. Action Type: Set Variables.
Set these (type % in a field to pick a data element):
eVar10: %Sidebar Link ID%
eVar11: %Sidebar Parent Section%
eVar12: %Click Page Name%
eVar13: %Sidebar Page + Item% (optional)
Events: event20 (set the type to Counter)
Keep changes.

Action 2: Send Beacon

Click Add again.
Extension: Adobe Analytics. Action Type: Send Beacon.
Choose s.tl(), link type Custom Link, and link name Sidebar Nav Click.
Keep changes. Make sure this action sits after Set Variables in the list.

Click Save.

Part 3: Optional rules

Section expand/collapse: duplicate the rule, change the selector to #ims-navigation button.section-control, and send a different link name and event.

Page views on route changes: Core has a History Change event (under Window), so this needs no custom code. Create a rule with that event, then add Set Variables (pageName from your page name data element) and Send Beacon with s.t(). Add a separate rule on Window Loaded for the first page view if you don't have one. Test it, because some Aura routing may not fire History Change reliably.

Part 4: Publish and test
Go to Publishing Flow, create a Library, and add your changed resources (data elements, rules, extensions).
Build to Development.
Load your site with the dev embed code, using the Experience Platform Debugger to swap in the dev library if needed.
Click a sidebar link and confirm the rule fires and the beacon carries eVar10 to eVar13 and event20.
If values show as empty, open the Console and run _satellite.setDebug(true), then click again to see which data element returned undefined.
Promote to Staging, then Production.
