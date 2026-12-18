---
name: validate-rendered-output
description: Pre-delivery gate for any change whose result is seen rather than read - a web page, a chart, a layout, CSS, an SVG, an image, a PDF or a slide. Load BEFORE you say that a visual change works, when the user reports a visual fault, before the second round of fixes for the same kind of fault, and before you build a layout from words about position. Tests, parsers and type checks prove that the output is well formed. They say nothing about where an element lands, how large it is, or what covers it. Triggers on "it looks wrong", "overlapping", "it disappeared", "the layout", "the chart", CSS, SVG, render, screenshot, headless browser, and any reply that would say "I have not seen it render".
---

# validate-rendered-output

A checklist to run **before** you say that a visual change works.

## Why this exists

Every rule below came from building a dashboard and its charts without a way to
see them. Each time, the agent reasoned from the source, wrote unit tests
against the drawing functions, and ended the report with a caveat. Each fault
then arrived as a sentence from the user, one fault per round.

## The core reframe

**"It renders" is three claims.** Passing one says nothing about the others.

| Claim | Question | Evidence |
| --- | --- | --- |
| **Syntax** | Is the output well formed? | a parser, a type check, unit tests |
| **Placement** | Does each element land where it should, at the size and colour it should have? | a screenshot, the rendered DOM, measured boxes |
| **Count** | How many instances of the fault exist, and not only the one that was reported? | a measurement harness |

---

## 0. Before the build — words about position or scope have two readings

- [ ] **Name the reading of a request about position before you build it.**
      Words such as "where it was", "above", "to the right" or "in the bar"
      often fit two layouts. Write the reading that you chose in one line.
      When two readings give different layouts, ask one question with a small
      text preview of each layout. In one session the agent built one reading
      of "where it was vertically" and the user stopped it. On the next
      request of that kind, a question with previews took one message and no
      extra round. A wrong guess costs a build, a check and a correction.
- [ ] **Words about scope have two readings too.** "These screens do not need
      X" can mean "remove X" or "remove what holds X". Describe the rendered
      screen in one line under each reading. If one result looks degenerate,
      such as an empty or near-empty section or a lone row, confirm before you
      build. In one session the user said that some error screens did not need
      an error code. The agent removed only the code row, and a help box was
      left with a lone timestamp row. After a change that hides X on some
      screens, list what is still visible on them.

---

## A. A parser checks syntax, not layout

- [ ] **Do not read a green parser or test run as a layout result.** A CSS
      parser, an HTML parser, a syntax check and 592 unit tests all passed a
      transition written on a property whose start value was `auto`, and
      `auto` does not interpolate. The class a parser cannot reach: a
      transition on a value that does not interpolate, a stacking or clipping
      ancestor, a value that resolves differently at the viewport in use, and
      anything that depends on measured height.
- [ ] **A successful parse can still differ from the intent.** Scan the parsed
      tree of a generated file for null values and for keys that you did not
      expect. Where the user names the tool that reads the file, check with
      that tool's parser if it is installed. Quote a scalar that holds a comma,
      a colon or a hash. In one generated API specification, an unquoted comma
      inside a flow mapping split one value into a stray key with a null value.
      The file parsed and its references resolved, and the user's editor
      extension crashed on that node.
- [ ] **A test that looks for text on the page can pass after the text moves
      out of view.** A test that joins the text of several sections still
      finds a warning that moved behind a button. Split guarded text in two
      lists: text that must show on the first render, and text that may sit
      behind a control. Check the first list against the first render only.
      When a change moves guarded text, do not also change the input of the
      test in the same change without a line that says so. Make the test fail
      one time on the moved text, and then decide.
- [ ] **Test a forbidden word on each run of text alone, never on the joined
      text.** Joined text has boundaries that the reader never sees. A pattern
      with a wildcard between two words matches across two runs: one test
      failed on a page that held no such phrase, because a run that ended in
      "all" stood next to a run that began with "time". Remove the sentences
      that deny the claim before the check, and fire the check one time on a
      page that holds the word. A false failure trains a person to loosen the
      check.

---

## B. See it — a browser is usually already installed

- [ ] **Render the input that the user will look at next, not a sample that
      shows the feature.** Before the report, ask what the user will open
      next: the output of a test script, an empty state, a row with no data.
      Render that input. A sample that you choose shows the case that you had
      in mind, and the user's next look is often the empty case. In one session
      a chat message was reformatted six times. Each round passed its tests and
      a printed sample with data in every row. The user's next look was always
      a test message with data in no row. In one round that message came out
      with ragged columns, because the column widths ignored the rows with no
      data.
- [ ] **When a reported fault does not reproduce, rebuild the user's state
      before you look for another cause.** A fresh page tests the empty state.
      A user reports from a full one. List the state that the user's page
      carries and a fresh page does not: a selection at its limit, filters, a
      long session, cached data. Reproduce with that state, and ask for the
      user's URL or state when you do not know it. In one session a click on a
      ticker seemed to do nothing for the user and worked on a fresh page. The
      agent proposed a second cause. The real cause was a selection list at
      its limit, with the refusal message in a panel out of sight.
- [ ] **A new caller of a shared renderer inherits none of the old caller's
      filters.** Read the old caller's input builder, and list each filter and
      each null check that it applies. Route the new caller through the same
      builder, or render the input that each filter exists to drop. Add the
      empty states that a live input has at certain times: before the first
      bar of the day, and while the market is closed. In one session a new
      caller built a point by hand and skipped the filter that dropped a null
      score. The first real use came minutes after the open, before any score
      existed, and the whole page went blank.
- [ ] **Text moved to another surface keeps words that point at the old one.**
      List each word that points at something on the old surface: a color, a
      position such as "below", a control, a pronoun whose subject is on the
      screen. Share the fact between the surfaces, and write the sentence again
      for each one. In one session a chat message reused a page's sentence
      that began "It is grey:". The message had no chart and no color, and a
      plain-text print of the message showed the fault at once.
- [ ] **When the real renderer is out of reach, say so, and render the
      closest stand-in at the target width.** A phone chat app, a mail client
      or a printer does not run in a headless browser. Render the output as
      fixed-width text at the width of the target, and name the stand-in in
      the report. For a phone held upright, about 40 characters is an estimate
      to check on the device. Say what the stand-in cannot show, such as how
      wide the client's font draws a wide character.
- [ ] **The absence of the preferred tool is not the absence of the
      capability.** When no browser extension or driver library works, look
      for an installed browser binary and use its headless mode (a run with no
      window). It needs no dependency, no extension and no install:

      ```
      chrome --headless --screenshot=out.png --window-size=1400,900 <url>
      chrome --headless --dump-dom <url> > dom.html
      ```

      In one session the agent closed five features with "I have not seen it
      render". When a whole section then vanished, it re-read the markup and
      found nothing. A browser had been installed the whole time. Three
      commands gave the answer: a container pushed the section 4460 pixels
      down. No reading of the source produces that number.

      For a probe that must run inside the page, such as a frame count or a
      scripted scroll, drive the same browser over the DevTools protocol.
      Start it with `--remote-debugging-port`, read the page's WebSocket
      address from `/json/list`, and send `Runtime.evaluate` with
      `awaitPromise`. A runtime with a built-in WebSocket needs no install;
      one such script was about 60 lines. Measure the idle frame rate first,
      and stop if it is not near the display rate.
- [ ] **Text in the built output is not text on the screen.** For built
      documentation, serve the output over HTTP, render it headless, and take
      a screenshot of the section that matters. Two builds both held the
      expected strings, and a render showed that one left a schema section
      empty. Also list what the build fetches: scripts from a CDN, telemetry,
      fonts.
- [ ] **For diagrams with no local renderer, render them in a blank page.**
      Open `about:blank` in the browser tool, import the renderer's ESM build
      from a public CDN, and render each block. Check for exceptions and for
      placeholder text. Take one screenshot, and delete any file that the tool
      wrote into the repository. Start no label with a number and a full stop,
      such as `1. `: one diagram renderer draws it as a placeholder for an
      unsupported list.
- [ ] **Serve a copy of the real data.** A look at the page must not be able to
      write to the real store or call a live system. Where the server has an
      offline flag, use it, and prove that the process you started is the one
      that answers (see `first-real-run`, section B).
- [ ] **A kept copy is as old as the day it was made.** Before the first look,
      query the copy for the rows that the change reads: the new table, the
      new column, the date of the newest row. Compare the count with the
      source. Where the feature has an empty state, first render one case that
      must not be empty, so that an empty answer is a fault and not a pass. In
      one check the safe copy predated the new table, and the page's empty
      state would have read as a pass.
- [ ] **In a git worktree, a named launch entry can run the main checkout.** A
      preview launcher may read the main checkout's launch configuration and
      start that code, on that checkout's copy of the data. Before the first
      screenshot, request one field or marker that only the changed code
      produces. Where the launcher cannot reach the worktree, start the server
      from the worktree on another port, attach the browser by its URL, and
      stop the server when the check ends. In one session the request for the
      new field came back empty, and that showed the fault before any
      screenshot.
- [ ] **A safe server can still change its copy.** "Cannot reach the live
      system" and "does not change" are two properties. A job that starts on
      load can clear or rewrite the copy: one cached answer held 109 rows, and
      the same request a minute later held 0. When you build a fake answer from
      the safe server, capture it one time and assert its size before the fake
      goes in. When a fake shows nothing, check the fake before the page.
- [ ] **Set up the safe server one time per session, not one time per
      check.** Make it a permanent named entry in the launch configuration,
      or put it in a configuration file that git does not track. Do not add
      and remove a temporary entry in a tracked file for each check. In one
      session that edit and its revert happened about 15 times, and each
      revert was a chance to commit a scratch path.
- [ ] **Keep one server and one tab for a loop of visual changes.** A static
      build is read from disk, so a reload after each build is enough. Close
      the tab and stop the server when the loop ends. In one session each
      check opened a new server and a new tab, four tabs stayed open, and the
      user asked why.
- [ ] **Read the screenshot, and search the rendered DOM** for the values that
      scripts wrote. Take the screenshot at the viewport size that the user
      has, and name that size.
- [ ] **Take a zoomed image of each hover and focus state that the change
      touches.** A full-page image at rest does not show a hover state, and a
      small element can be wrong at a size that a full-page image hides.
- [ ] **Do not trust one capture from a hidden or background browser pane.**
      A background page can paint late, so the capture can be older than the
      DOM. When such a capture shows a fault, or shows a fix, measure the DOM
      and take a second capture before you act. In one session two captures
      showed faults that did not exist.
- [ ] **Before you time a motion, count the frames that the page draws.**
      Count animation frames for one second, with a timeout. A hidden or
      background pane gives few frames or none: a frame loop never ran, an
      animation stayed at time 0, and a smooth scroll did not move. None of
      that is a fault of the page. Check that the page is visible and in front,
      or ask the user to show it, or use a headless browser. A run where the
      "off" case is slower than the "on" case is a sign of a throttle, not a
      result. In one session three frame logs gave 33 ms, 1000 ms and 1000 ms
      per frame, and all three measured the throttle.
- [ ] **A capture is evidence only of the moment it was taken.** A capture
      taken right after an input can be from before the page drew the input,
      and a zoom tool can crop the last full capture, not the page now. Take a
      fresh capture after the last input and before any crop. When an image and
      a read of the page state disagree, take a new capture before you believe
      either one. In one session this happened four times, and each time the
      fresh capture agreed with the state.
- [ ] **Read the state after each input, not after a batch.** A check that
      repeats an action can undo it. A second click on a toggle closes what the
      first click opened, and the result reads as a dead control. Before you
      click a control a second time, ask whether it is a toggle. When a control
      seems to do nothing, click it one time from a known state and read the
      state before you call it a fault.
- [ ] **A native pop-up is outside the page.** A date picker, a select list or
      a colour picker is drawn by the browser, so no page capture and no DOM
      read shows it. Check the attribute that drives it, and say in the report
      that the pop-up itself is unseen. Close it with Escape before the next
      capture.
- [ ] **See a state that depends on the time with a fake clock.** Replace the
      date object in the page with a fixed time, then wait for the page's own
      timer. This shows a label that appears only during market hours, or a
      notice that appears only after a date, with no wait and no live call.
      Say which source of the state the check used. When the page can also
      take that state from a live system, the fake clock does not prove that
      path.

---

## C. Measure it — build the harness at the second report

- [ ] **At the second report of the same kind of fault, build the smallest
      harness that turns the output into numbers.** Run the page's own drawing
      function with no browser window, print what it produced, and compute
      the property in question: do two label boxes overlap, does a marker's
      colour differ from the line under it, does a label sit above or below
      its point. Over five rounds of chart feedback, two rounds fixed the wrong
      thing first. A harness of about fifty lines found that 9 of 12 labels sat
      below their point, where the user had noticed one or two. After that,
      each round took one attempt.
- [ ] **Derive each fix from a measurement, not from the description of the
      fault.** A description gives one fault per round. It never says how many
      other instances exist, and that count decides whether the fix is a patch
      or a rule.
- [ ] **Measure the rendered box of each new element.** A new element can
      receive a rule that was written for something else. In one session a
      rule that sized every chart `svg` in a panel drew a new 13 px icon very
      large. The probe read the opacity of the icon and the height of its
      strip, and both were correct. A probe confirms only the properties that
      you chose, so add the width and height of each new element, and compare
      them with the size that the change intends.
- [ ] **A drawing that scales with its container scales its text too.** For an
      SVG with a fixed `viewBox`, or a canvas that stretches to its box,
      measure the rendered height of the smallest text at the narrowest and
      at the widest container that the page allows. In one session a chart's
      text measured 7 px in a 342 px box on a phone, and would have measured
      about 17 px in a 1064 px row. A screenshot at one width showed neither.
      When the two heights differ by more than about 1.5 times, draw at the
      measured width in pixels, one unit per pixel, and give the drawing a
      minimum width with a sideways scroll below it.
- [ ] **Measure the axes that the change should not move, too.** A fix for one
      axis can move the element on the other. One header was made bold on
      hover, with a hidden bold copy to hold its width. A check of every
      column's left edge matched to 0.1 px, and the header still sat 3 px below
      its neighbours, because the hidden copy set its baseline. Measure both
      axes of the changed element and of one neighbour, at rest and in the
      changed state. For text, read the text's own box, not only its cell.
- [ ] **Measure a motion over time, not at its end.** A transition is a claim
      about time, and a still capture cannot check it. Sample each moving
      property on each frame, from the input to the end: opacity, transform,
      scroll position, colour. Put two motions that run together on one time
      axis, because one can hide the other. In one session a smooth scroll took
      0.6 s and a fade took 0.2 s, so the fade ended before its panel came into
      view. Both passed alone.
- [ ] **Measure the longest gap between frames, too.** A motion can reach each
      position that it should and still stall. To find the cause, switch off the
      parts of the motion one at a time with a style injected into the live
      page, before you edit any source. Run each case at least twice, because
      the first run can be an outlier. In one session one part of three carried
      a stall of 700 to 1000 ms: a margin animation on an `svg` root made the
      browser lay out thousands of children again on each frame.
- [ ] **Where the frame clock is slow or stopped, set the time yourself.**
      Get the animations with `getAnimations()`, pause each one, and set its
      `currentTime` to a list of fixed times. Read the computed values at each
      time. This proves the path of a CSS animation with no live frame clock.
      In one session two samples 400 ms apart were equal, because the pane did
      not advance the clock. Five fixed times then showed a pulse move down the
      rows, with the same count of bright rows at each time.
- [ ] **A probe can cause the fault it reports.** After a harness reports a
      fault, read back the state that its own actions can move: the scroll
      offset of every ancestor, focus, hover, open menus. Then reproduce the
      fault with one real input before you file it or fix it. In one session a
      harness called `scrollIntoView` on each button. That call also scrolled
      a clipped ancestor 539 px sideways, and the harness reported 108 of 127
      buttons covered. With vertical scrolls only, 19 of 19 received the
      pointer. Prefer a move that touches one axis or one element, such as
      `window.scrollBy`.
- [ ] **An empty report from a performance observer may be a blind one.**
      Before you trust "no long task", block the main thread on purpose for
      about 100 ms and check that the observer reports it. In one hidden pane
      a 120 ms busy loop also gave an empty list. Where the observer is blind,
      measure the block with chained timers of about 5 ms, and record the
      longest gap between them. That probe found 86 ms for one panel and
      306 ms for six.
- [ ] **Split a motion fault into "during the input" and "after it rests".**
      Script two inputs: one with no rest, and one with rests longer than any
      debounce in the code. In one session a continuous drag had no frame
      over 17 ms, and a scroll with rests had frames up to 233 ms. So the
      stall came from work that runs after the input stops.
- [ ] **A break check starts with a control run.** A check that breaks each
      line and counts a failing run as "caught" counts every break when the
      suite is already red. Run the whole suite first, and stop when it fails.
      Count a break as caught only when a named test fails that passes in the
      control. In one session such a check reported 24 of 24 caught while one
      test was already failing. With the control run, one of the 24 was a
      real miss.
- [ ] **Before you edit app code for an upgrade of a UI dependency, measure
      what changes.** Diff the custom properties, the attributes and the host
      CSS of the two bundles. Measure the rendered size at phone, tablet and
      desktop widths, from a static harness kept outside the repository. Search
      for hard-coded dimensions and snapshots that depend on that size. Show a
      table of before and after, and only then ask about scope. In one session
      a request to add a documented feature of a component was a major
      upgrade. The new version renamed its styling hooks and changed the
      component's size, and both changes fail silently.
- [ ] **Screenshot baselines are per platform.** Find the platform suffix
      that CI uses. To update the baselines after a failure, first take the
      "actual" images from the report artifact of the failed job. Second
      choice: run the CI image locally. For a test that CI never reached, copy
      another platform's image only after a check with the comparator, and
      say so. Look at each new image before you commit it. In one session the
      snapshots made again on a laptop updated only that platform's
      baselines. Several turns went to an attempt to run the CI image, while
      the report artifact of the failed job already held the images.
- [ ] **Keep the harness as the regression test.**
- [ ] **Say what the harness cannot do.** It shows that the output is well
      formed and that the properties you chose to measure hold. It cannot show
      that the page looks right. Do not let a reader take it for having seen
      the page.

---

## Enforcement

Do not summarise this skill and move on. Before you say that a visual change
works, state in the response which of these you did:

1. **Syntax:** which parser, check or test ran.
2. **Seen:** a screenshot, and at which viewport size. Name the input that
   you rendered, and say whether it is the input that the user will see next.
   Name each hover or focus state that you saw zoomed. Name what no capture
   could reach, such as a native pop-up or a client app, as unseen, and name
   the stand-in that you rendered in its place.
3. **Measured:** which property, over how many instances. For a new
   element, include its box. For a drawing that scales with its container,
   give its smallest text height at the narrowest and the widest width. For a
   motion, give the frame count per second that the page drew during the
   measurement, and the longest frame gap.

If you did neither 2 nor 3, write "the layout is unchecked", in those words,
and name the specific things that a person should look at.

---

## Recommended activation setup

Description matching can miss this gate, because it must fire at the end of a
change, when the work feels done. Put a trigger in the global or the project
`CLAUDE.md`:

```markdown
**Before you say that a visual change works, and when the user reports a
visual fault, load the `validate-rendered-output` skill and work through it.**
```

## Boundary with neighbouring skills

- **`first-real-run`** — *has this code met the real thing*. Its section E
  covers how to prove a port that must change nothing, and that applies to a
  port of a page too.
- **`validate-extraction-output`** — the numbers that a page shows are claims
  about data, and that skill covers them.
- **Design and browser skills** — a design skill says how a page should look.
  A browser skill gives the tools to see it. This skill asks whether you have
  evidence that the page does what you say.
