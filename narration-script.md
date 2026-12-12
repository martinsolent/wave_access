# Checking accessibility with WAVE

## 01. Install the WAVE extension

WAVE is a browser extension from WebAIM that marks up accessibility problems directly on a web page. In the Chrome Web Store, search for WAVE Evaluation Tool and check the publisher is WebAIM. Choose Add to Chrome, then Add extension. Then pin it from the Extensions menu so the icon is always to hand.

## 02. Open the page and run WAVE

Go to the BBC News home page and let it finish loading. Then click the WAVE icon in your toolbar. A sidebar opens on the left, and icons appear on the page where WAVE has found something. Scroll down. WAVE has checked the whole page, including everything below the first screen. Don't let the number of icons put you off. We'll take them one group at a time.

## 03. Read the summary

Start with the Details tab, which counts what WAVE found. Errors and contrast errors are problems to fix. Alerts are things for you to judge. Features, structure and ARIA show what the page does to help assistive technology. This capture has 30 errors and an AIM score of 6.2. A second run minutes later found 32 alerts, so expect your numbers to differ.

## 04. Investigate the errors

Look at the errors first. Here all 30 are broken ARIA references. That means an ARIA attribute points to an ID that WAVE can't find on the page. Click an icon to jump to it, and use the information button to read why it matters and how to fix it. The Code panel at the bottom of the window shows the HTML involved.

## 05. Judge the alerts

Next, the alerts. These are prompts to look more closely, and some will turn out to be fine. There are 23 long pieces of alternative text. Read them and decide whether every word helps. On the page, an orange icon beside More flags suspicious link text. Would More make sense on its own? The one beside Home flags a redundant link, where neighbouring links go to the same place. A possible heading is text that looks like a heading. Check how it's marked up. WAVE can tell you alt text exists, but only you can tell whether it describes the picture well.

## 06. Check colour contrast

Open the Contrast tab. Click the red contrast error icon to load the colours of the failing element. Be careful here. Until you click an icon, the panel shows default colours, so this 8.59 to 1 pass is not the BBC's result. To find the failing text, look for the red icon on the page. Here it sits beside Best of the BBC. The words look readable against the pink, so confirm it with the eyedropper before you report it. Normal text needs a ratio of at least 4.5 to 1. Large text needs 3 to 1. Check text over images and gradients yourself, because WAVE won't flag it.

## 07. Check headings and landmarks

The Structure tab shows the page as a screen reader user might move through it. First come the landmarks: header, navigation, search and main. Then the headings. The page goes from a level one heading straight to level three. That skipped level is worth reporting. Headings should form a sensible outline. Further down it's done properly. Weekend picks is a level two heading, with level three stories under it. So only the top stories are missing a level two heading above them.

## 08. Check the focus order

The Order tab numbers every link and button in the order a keyboard reaches it. The list gives each item's role and name, which is what a screen reader announces. Follow the arrows and ask whether the order makes sense when you read the page. Skip to content near the start is a good sign. It lets keyboard users jump past the menus. Watch for numbers where there's nothing to see, such as these in the left margin. Or this row, running off both sides of the page. Tab through and check where the focus really goes.

## 09. Turn styles off

Now switch Styles off at the top of the sidebar. The page loses its CSS, so you see the content in the order it's written. It should still make sense. Here the site menu appears twice. Check whether keyboard or screen reader users would meet both.

## 10. Test what WAVE cannot

WAVE only finds some problems, so finish with checks by hand. First, use the page with only the keyboard. Zoom to 200 per cent and look for content that gets lost or overlaps. Check that videos have captions. Then listen to the page with a screen reader, such as VoiceOver or NVDA.

## 11. Record what you found

Finally, write up each issue: what it is and where you found it. Add the WCAG success criterion it relates to. Say who it affects. And suggest a fix. Now try it on a website of your own.

