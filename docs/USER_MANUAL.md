---
last_updated: 2026-12-07
version: 6.4.1
product_versions:
  android: "1.3.0"
  ios: "1.3.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

Bash Practice is an app for learning common bash commands and testing yourself
on them. It is for people who are new to the Linux or macOS command line, or
who want to refresh their memory of everyday commands, their options, and the
operators that join and redirect them.

The app includes a built-in library of 68 commands and operators in ten
categories. You can read about each one, mark it as learned, take quizzes,
practice pipelines, and try examples in an emulator that shows their recorded
output.

| Item | Details |
| --- | --- |
| Platform | Android phones and tablets; iPhone and iPad |
| Interface | Four tabs for **Home**, **Practice**, **Emulator**, and **Docs** (from version 1.2.0; see below) |
| Version | 1.3.0 on Android and iOS |

<!-- Verified from: platform/android/app/build.gradle.kts [versionName, minSdk] -->
<!-- Verified from: platform/ios/bash-practice.xcodeproj/project.pbxproj [MARKETING_VERSION, TARGETED_DEVICE_FAMILY] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeTab.kt [HomeTab] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [AppTab, AppTabs] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/CommandLibrary.kt [CommandLibrary.all] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [CommandCategory] -->

Bash Practice does not run bash commands or connect to a shell or server. It
checks your quiz answers on the device.

<!-- Verified from: dev-docs/website/privacy_page.md [Internet] -->

Version 1.2.0 on Android and iOS adds a paid add-on named **Premium**. It is a
one-time purchase, not a subscription, sold through Google Play on Android and
the App Store on iOS. It adds an Advanced pack of 32 commands in four more
categories (**Flow Control**, **Functions & Arrays**, **Script Tools**, and
**Jobs & Automation**), 12 more pipeline questions, and five more guides. The
app without Premium is named **Standard**. Standard has the 68 commands and
operators, 14 pipeline questions, and six guides described here. See
[Unlock Premium](#unlock-premium).

<!-- Verified from: platform/ios/bash-practice/advanced-commands.json -->
<!-- Verified from: platform/ios/bash-practice/advanced-guides.json -->
<!-- Verified from: platform/ios/bash-practice/Practice/Pipeline.swift [PipelineLibrary.advanced] -->
<!-- Verified from: platform/ios/bash-practice/Premium/Premium.swift [PremiumProduct, Premium] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/AdvancedCommandLibrary.kt [advancedCommands] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/guides/AdvancedGuideLibrary.kt [advancedGuides] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Pipeline.kt [PipelineLibrary.advanced] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Premium.kt [PremiumProduct] -->

### Changes in Version 1.2.0

This manual describes version 1.2.0 on Android and iOS, with the **Home**,
**Practice**, **Emulator**, and **Docs** tabs. Version 1.1.0 has the same
command library, quizzes, and pipeline practice, arranged differently:

| In this manual | In version 1.1.0 |
| --- | --- |
| **Home** tab | Not present; the app opens on the **Learn** tab |
| **Commands** in the **Docs** tab | The **Learn** tab |
| **Guides** in the **Docs** tab | The **Docs** tab (Android 1.1.0 and iOS 1.1.0) |
| **Emulator** tab | **Practice Terminal** in the **Practice** tab (Android 1.1.0 and iOS 1.1.0) |
| **Send Feedback** on **Home** and under **About** | **More options** (three dots) on each tab on Android; under **About** in **Docs** on Android and iOS |

Version 1.1.0 also has a **Progress** tab, which shows learned and quiz
totals and holds **Reset All Progress**. Version 1.2.0 does not have that tab;
**Reset All Progress** is under **About** in **Docs**. Version 1.3.0
shows these totals again, on a **Progress** card on **Home**; see
[View Your Progress](#view-your-progress). Commands you marked as
learned and your quiz answers are kept when you update. In version 1.1.0 a
pipeline round has 5 to 14 questions, and the length you
choose is not kept after you close the app.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [TabHost] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [guideItems, ResetRow] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [GuideList] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [AppTabs] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/CommandProgress.kt [CommandProgress] -->
<!-- Verified from: platform/ios/bash-practice/Progress/ProgressFile.swift [load] -->

## Installation and Setup

### Check the System Requirements

| Requirement | Details |
| --- | --- |
| Device | Android phone or tablet, or iPhone or iPad |
| Operating system | Android 8.0 or later, or iOS 17 or later |
| Account or sign-in | None required |
| Internet connection | Not required to learn or practice |

<!-- Verified from: platform/android/app/build.gradle.kts [minSdk = 26] -->
<!-- Verified from: platform/android/app/build.gradle.kts [libs.billing.ktx] -->
<!-- Verified from: dev-docs/website/privacy_page.md [Internet, Purchases] -->
<!-- Verified from: platform/ios/bash-practice.xcodeproj/project.pbxproj [IPHONEOS_DEPLOYMENT_TARGET] -->

### Install on Android

Install Bash Practice from
[Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.bashpractice).
It needs no account.

<!-- Verified from: platform/android/app/build.gradle.kts [applicationId] -->

### Install on iOS

Install Bash Practice on your iPhone or iPad from the
[App Store](https://apps.apple.com/app/id6837567763). It needs no account.

<!-- Verified from: platform/ios/bash-practice.xcodeproj/project.pbxproj [PRODUCT_BUNDLE_IDENTIFIER, IPHONEOS_DEPLOYMENT_TARGET] -->

### Set Up the App

No setup is needed. The command library is included with the app, and your
progress starts empty the first time you open it.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/CommandLibrary.kt [CommandLibrary] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/ProgressRepository.kt [ProgressRepository] -->

## Starting the Program

### Open Bash Practice

1. On your Home screen or in your app list, tap **Bash Practice**.
1. The app opens on the **Home** tab, which has a card for each of the other
   tabs.

<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [app_name] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [selectedTab = HomeTab.HOME] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [tab = AppTab.home] -->

### Close Bash Practice

The app has no quit command. Leave it the way you leave any app on your
device, such as by going to the Home screen. Learned commands and quiz answers
are saved as you go.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailViewModel.kt [toggleLearned] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizViewModel.kt [submit] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [submit] -->

## Getting Around

The app has four tabs.

| Tab | What you find there |
| --- | --- |
| **Home** | A card that opens each of the other tabs, and **Send Feedback** |
| **Practice** | Command quizzes and pipeline exercises |
| **Emulator** | A prompt where you type examples to see their recorded output |
| **Docs** | **Commands**, the searchable command library, and **Guides**, six guides with worked examples plus privacy information, feedback, **Reset All Progress**, and the app version under **About**. In version 1.2.0 on Android and iOS, **About** is a third part of **Docs** instead of a section under **Guides**, and starts with **Premium** |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeTab.kt [HomeTab, homeDestinations] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [PracticeScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/terminal/TerminalScreen.kt [TerminalRoute] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [DocsSegment, DocsScreen] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [AppTabs] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [DocsSegment, DocsView] -->

On an Android phone the tabs appear in a bar at the bottom of the screen; on
a tablet or other wide window they appear in a rail at the side. On iPhone
and iPad they appear in the tab bar.

A screen you open from a tab, such as a command page or a guide, opens inside
that tab, and the tabs stay in view. On Android this also applies to quizzes
and pipeline rounds; on iPhone and iPad those fill the screen until you finish
or end them. Each tab keeps its place while you use another one.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [FloatingTabBar, TabRail, RailMinWidth, PushedScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/Navigation.kt [MainNavigation, tabEntryProvider] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [fullScreenCover] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [TabView] -->

The **Home** tab shows the app's name and three cards: **Practice**,
**Emulator**, and **Docs**. Tap a card to open that tab. Below the cards,
**Send Feedback** opens the feedback screen. In version 1.3.0, a
**Progress** card sits between the three cards and **Send Feedback**. It shows
how many commands you have marked as learned and your quiz accuracy, and
opens the **Progress** screen.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [HomeScreen, DestinationCard, ProgressCard, FeedbackPill] -->
<!-- Verified from: platform/ios/bash-practice/Views/HomeView.swift [HomeView, ProgressCard] -->

In **Docs**, tap **Commands** or **Guides** at the top to switch between the
command library and the guides. Tap a command or a guide to open it. Use the
back button at the top left to return. On Android you can also use the system
Back gesture, which returns to **Home** from the other tabs.

In version 1.2.0 on Android and iOS, the control at the top of **Docs** has
three parts:
**Commands**, **Guides**, and **About**. **About** holds **Unlock Premium**
(or **Premium: Unlocked**), then **Privacy Policy** and **Send Feedback**, then
**Reset All Progress** with the app version beneath it. **Privacy** is named
**Privacy Policy** and opens the privacy policy in your browser.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [SegmentedControl, DocsSegment, aboutItems] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [DocsSegment, AboutList] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeTab.kt [afterBack] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/Navigation.kt [MainNavigation] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [Picker] -->

The library uses these categories:

| Category | Examples |
| --- | --- |
| Getting Help | `man`, `help`, `type`, `history` |
| Files & Folders | `ls`, `cd`, `cp`, `rm`, `find` |
| Viewing Files | `cat`, `less`, `head`, `tail` |
| Text Processing | `grep`, `sed`, `awk`, `sort` |
| Pipes & Redirection | `\|`, `>`, `>>`, `2>`, `&&` |
| Permissions & Users | `chmod`, `chown`, `sudo` |
| Processes & Jobs | `ps`, `kill`, `jobs`, `fg` |
| Variables & Scripting | `echo`, `export`, `source`, `test` |
| System & Archives | `df`, `du`, `tar`, `gzip` |
| Networking | `curl`, `ping`, `ssh`, `scp` |

In version 1.2.0 on Android and iOS, Premium's Advanced pack adds four
categories:

| Category | Examples |
| --- | --- |
| Flow Control | `if`, `case`, `for`, `while`, `[[` |
| Functions & Arrays | `function`, `local`, `getopts`, `declare`, `mapfile` |
| Script Tools | `set`, `trap`, `mktemp`, `timeout`, `realpath` |
| Jobs & Automation | `bg`, `wait`, `pgrep`, `crontab`, `rsync` |

Commands such as `if` and `for` are **Shell keyword** entries: words with a
special meaning in bash's grammar.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/CommandLibrary.kt [CommandLibrary.all] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [category_*] -->
<!-- Verified from: platform/ios/bash-practice/advanced-commands.json -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [CommandCategory, CommandKind.KEYWORD] -->
<!-- Verified from: platform/ios/bash-practice/Views/CommandCategory+Display.swift [CommandCategory.title, CommandKind.title] -->

The app follows your device's light or dark appearance.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/ui/theme/Theme.kt [BashPracticeTheme] -->
<!-- Verified from: platform/ios/bash-practice/Theme/Theme.swift [Theme] -->

## Everyday Tasks

### Browse and Search the Command Library

1. Tap the **Docs** tab. It opens on **Commands**; if **Guides** is showing,
   tap **Commands**.
1. Scroll through the categories, or tap the search field. The empty field
   shows **Command, operator, or task** on Android and **Commands, aliases, or
   tasks** on iOS.
1. Type part of a command's name, another way of writing it, or words from its
   description. The list shows only matching entries.
1. Tap a command to open it.

To clear the search, tap **Clear search** (the X) in the field. A check mark
next to a command means you marked it as learned. If nothing matches, the app
says there are no results for your search.

In version 1.2.0 on Android and iOS with Standard, the Advanced pack's
categories are listed
after the others, and their commands show a lock. Each of those categories
ends with **Part of the Advanced pack. Tap a command to see Premium.** Tapping
a locked command opens the **Premium** screen. With Premium, they open like
any other command.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [commandItems, SearchField, CommandListItem, NoResults] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [CommandList, LockMark] -->
<!-- Verified from: platform/ios/bash-practice/Commands/CommandLibrary.swift [sections] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/CommandListViewModel.kt [commandSections] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [CommandList, CommandRow] -->
<!-- Verified from: platform/ios/bash-practice/Theme/Components.swift [SearchField] -->

### Study a Command

The page for a command shows:

- Its category and kind. The kind is **Shell builtin** (part of bash itself),
  **Program** (a separate program on the system), or **Operator** (symbols
  that join or redirect commands, such as `|`).
- Its name and a short summary of what it does.
- **Syntax**, showing its common options.
- **Also written as**, when bash accepts another spelling, such as `.` for
  `source`.
- **Examples**, each with an explanation and its recorded **Output**: what
  the terminal prints when you run it, or a note that the command prints
  nothing when it succeeds. The app never runs commands.
- **Tip**, for some commands.
- On Android, **Quiz record: X of Y correct**, after you have answered quiz
  questions about it.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailScreen.kt [CommandDetails] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [CommandKind, Command.alternatives] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/ui/WorkedExample.kt [WorkedExample, RecordedOutput] -->
<!-- Verified from: platform/ios/bash-practice/Views/CommandDetailView.swift [CommandDetailView] -->
<!-- Verified from: platform/ios/bash-practice/Views/ExampleRow.swift [ExampleRow] -->

### Copy a Command

1. Open a command's page.
1. Next to the syntax or an example, tap the copy button.
1. The text is placed on the clipboard so you can paste it into another app,
   such as a terminal.

Android 13 and later show their own confirmation when text is copied; earlier
versions show a short **Copied** message. Other apps can read text you paste
into them. Examples in the guides and in quiz feedback have the same copy
button.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/ui/Components.kt [CodeBlock] -->
<!-- Verified from: dev-docs/website/privacy_page.md [Files and clipboard] -->
<!-- Verified from: platform/ios/bash-practice/Theme/Components.swift [CodeBlock] -->

### Mark a Command as Learned

1. Open a command's page.
1. Tap **Mark as Learned** at the bottom of the screen. The button changes to
   **Learned** on Android and **Mark as Not Learned** on iOS.
1. To undo it, tap the button again.

Learned commands show a check mark in the **Commands** list in **Docs**, and
you can leave them out of a quiz by choosing **Not Yet Learned**. If the
change cannot be saved, the app shows **Couldn't update progress** on Android
or **Couldn't save progress** on iOS and leaves your progress unchanged.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailScreen.kt [LearnedButton, SaveFailedDialog] -->
<!-- Verified from: platform/ios/bash-practice/Views/CommandDetailView.swift [toggleLearned] -->
<!-- Verified from: platform/ios/bash-practice/BashPracticeApp.swift [AppContent] -->

### Take a Quiz

1. Tap the **Practice** tab.
1. Under **Quiz Type**, choose a quiz type:
   - **Multiple Choice**: pick the right command from four choices.
   - **Type the Command**: read the description and type the command.
1. Under **Commands**, tap the **Practice** row and choose which commands to
   include.
1. Use the minus and plus buttons next to **Questions** to choose how many
   questions to ask.
1. Tap **Start Quiz**.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [QuizTypeOption, ScopePicker, CountStepperRow] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [PracticeView, scopeRow] -->

| Option | Default | Accepted values |
| --- | --- | --- |
| Quiz Type | **Multiple Choice** | **Multiple Choice** or **Type the Command** |
| Practice | **All Commands** | **All Commands**, **Not Yet Learned**, **Needs Review**, or one category |
| Questions | 10 | 5 to 30, in steps of 5 |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeViewModel.kt [PracticeSettings, MIN_QUESTIONS, MAX_QUESTIONS, QUESTION_STEP] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [count, countRange, countStep] -->

**Needs Review** holds commands you have missed at least once and answer
correctly less than 70% of the time.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/CommandProgress.kt [needsReview] -->

Each question in a quiz is about a different command. If your selection has
fewer commands than the number of questions, the quiz asks one question per
command. On Android, the **Practice** menu shows how many commands each of the
first three choices contains. **Start Quiz** is unavailable when the selection
is empty, and a note below it explains why.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Quiz.kt [QuizBuilder.makeQuestions] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [scopeTitle, canStart] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [CardFooter] -->

The app keeps these choices while it is open, but not after it closes.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeViewModel.kt [settings] -->

In version 1.2.0 on Android and iOS, quizzes with Standard never ask about an
Advanced pack
command, and the **Practice** row offers only the ten Standard categories.
With Premium, **All Commands** holds 100 commands and the four Advanced pack
categories can be chosen too. With Standard, **Unlock Advanced Topics** at the
end of the **Practice** tab opens the **Premium** screen.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeViewModel.kt [PracticeUiState.categories, PracticeSettings.availableWith] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [PracticeScreen, onUnlock] -->

<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [commands, scopes, unlockAdvancedTopics] -->
<!-- Verified from: platform/ios/bash-practice/Commands/Command.swift [CommandCategory.available] -->

### Answer Quiz Questions

The quiz shows the question number at the top, such as **1 of 10**, and a
progress bar. A caption above each question names its kind:

- **Command** or **Operator**: the question is a description of what a command
  or an operator does.
- **Task**: the question is a task, taken from one of the command's examples.

When the answer to a task question is an operator, the quiz shows the example
command with the operator replaced by a blank; iOS captions that question
**Operator**. In a **Multiple Choice** quiz, the other three choices come from
the same category when possible. Android task questions use examples led by
the answer or its other spelling. Choices exclude other commands in that
example and known equivalent answers.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Quiz.kt [QuestionKind, QuizBuilder] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [QuestionContent, questionKindLabel] -->

On iOS, a task question uses only an example that starts with the command or one
of its other spellings, so the command is its answer. For an operator, the
other choices are operators. On iOS, the other choices never include a command
that appears in the example, or `type` when the answer is `which`, or `printf`
when the answer is `echo`.

<!-- Verified from: platform/ios/bash-practice/Practice/Quiz.swift [QuizQuestion.tasks, QuizQuestion.wrongChoices, QuizQuestion.blankedCode] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [prompt] -->

In a **Multiple Choice** quiz, tap one of the four choices. The correct choice
is highlighted with a check mark, and a wrong choice you picked is highlighted
with an X.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [Choices] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [mark] -->

In a **Type the Command** quiz:

1. Read the description or task.
1. Type the command after the **$** prompt.
1. Tap **Check**, or tap the done key on the keyboard.

Typed answers are case-sensitive, just as bash is: `ls` is correct but `LS` is
not. Spaces before and after the answer are ignored. Other spellings shown
under **Also written as** are accepted too, such as `.` for `source` and `[`
for `test`.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [TypedInput] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [Command.matches] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [typedAnswer] -->

After you answer, the app shows **Correct!** or tells you the answer:
**Not quite. The answer is** followed by the answer on Android, and **Not
quite** with the **Answer** on iOS. It then shows an example of the command
with its explanation. For a task question it also shows the command's summary.
Tap **Next Question** to continue, or **See Results** after the last question.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [Feedback, bottomBar] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Quiz.kt [QuizQuestion.example] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [feedback] -->

Each answer is saved as soon as you give it. If it cannot be saved, the app
shows **Couldn't save your answer**. To leave a quiz early, tap **Close** (the
X) at the top left; answers you already gave stay saved. The app asks **End
this quiz?**; tap **End Quiz** to leave. On Android, the system Back gesture
asks the same question.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizViewModel.kt [submit] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [QuizScreen, ConfirmDialog] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizView.swift [confirmationDialog] -->

### Review Your Quiz Results

At the end of a quiz, the **Results** screen shows your score, such as **8 /
10**, with a short message. **Review These** lists each command you missed
with its summary. Tap **Done** to return to the **Practice** tab.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [QuizResults] -->
<!-- Verified from: platform/ios/bash-practice/Views/QuizSummary.swift [QuizSummary] -->

### Read a Guide

1. Tap the **Docs** tab, then tap **Guides**.
1. Tap a guide: **Command Conventions**, **Paths and Wildcards**, **Quoting
   and Variables**, **Piping Techniques**, **Redirection**, or **Exit Status
   and Chaining**.

Each section explains a technique and shows worked examples with their
recorded output. Tap the copy button beside an example to put the command on
the clipboard.

In version 1.2.0 on Android and iOS, **Guides** lists the six guides, then an
**Advanced**
section with five more: **Writing Scripts**, **Functions and Arguments**,
**Loops and Conditions**, **Parameter Expansion and Arrays**, and **Traps and
Debugging**. With Standard they show a lock, and tapping one opens the
**Premium** screen.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [guideItems, GuideScreen] -->
<!-- Verified from: platform/ios/bash-practice/advanced-guides.json -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [GuideList, GuideView] -->
<!-- Verified from: platform/ios/bash-practice/guides.json -->

### Use the Emulator

1. Tap the **Emulator** tab.
1. After the **$** prompt, type an example from **Docs**, such as `pwd`, or
   tap **Try an Example** (the dice) at the top right to fill in a random one.
1. Tap **Run**, or press the Go key on the keyboard. For `pwd`, the recorded
   output is `/home/alex/projects/site`.
1. If you enter a known command with different arguments, the emulator lists
   that command's examples. Tap one to fill it in, then tap **Run**.
1. Tap **Clear Screen** (the eraser) at the top right, or enter `clear`, to
   empty the screen.

The emulator looks up examples on the device. It never runs what you type and
never changes files. If you enter something that is not in the command
library, it tells you to find an example in **Docs**.

In version 1.2.0 on Android and iOS with Standard, entering an Advanced pack
command, such as
`pgrep nginx`, shows a note that the command is part of the Advanced pack and
that Premium is unlocked under **Docs**, **About**. It does not show the
recorded output. With Premium, the emulator answers the Advanced pack's
examples too.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/PracticeTerminal.kt [reply, TerminalReply.Locked, forPremium] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/terminal/TerminalScreen.kt [TerminalScreen, TerminalTools, TerminalHistory] -->
<!-- Verified from: platform/ios/bash-practice/Views/EmulatorView.swift [EmulatorView, EntryView] -->
<!-- Verified from: platform/ios/bash-practice/Practice/PracticeTerminal.swift [PracticeTerminal.reply] -->

### Practice Pipelines

A pipeline joins commands with `|` so that each one works on the output of
the one before it. Each question gives an everyday task, such as counting the
lines of a log file that contain 404.

1. Tap the **Practice** tab and scroll to **Pipelines**.
1. Choose how to answer:
   - **Pick the Pipeline**: choose the pipeline that does the task from four.
     Each wrong choice has one command swapped for a likely mistake.
   - **Build the Pipeline**: tap the commands into order. One command is a
     decoy that the pipeline does not need.
1. Use the minus and plus buttons next to **Questions** to choose from 1
   question up to all 14 pipeline exercises. The first round has 10; after
   that, the app remembers your choice, even after you close it.
1. Tap **Start Pipeline Quiz**.
1. For each question, tap a pipeline under **Answer Choices**, or tap
   commands under **Commands** to place them in **Your Pipeline**. Tap a
   command you placed to take it back out.
1. Tap **Check Answer**.

After each answer, the app shows the right pipeline and explains how it
works. Tap **Next Question** to continue, or **See Results** after the last
question. **Pipeline Results** shows your score and lists the pipelines you
missed under **Pipelines to Review**; tap **Done** to return to **Practice**.
Pipeline answers are not added to your quiz record or to **Needs Review**.

To leave early, tap **End Practice** at the top left. The app asks **End this
practice?**; tap **End Practice** again to leave. On Android, the system Back
gesture asks the same question.

In version 1.2.0 on Android and iOS, a round with Premium has 1 to 26
questions, because
Premium adds 12 pipelines, such as counting the cron jobs in a crontab or
printing the full paths of the scripts in a folder. With Standard it stays at 1
to 14 and uses only the Standard pipelines. A saved choice above what is on
offer is lowered to the largest number available.

<!-- Verified from: platform/ios/bash-practice/Practice/Pipeline.swift [PipelineLibrary.available, PipelineSession.questionCount] -->

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Pipeline.kt [PipelineQuizBuilder, PipelineLibrary.available, MIN_PIPELINE_QUESTIONS, DEFAULT_PIPELINE_QUESTIONS, restoredPipelineQuestionCount] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/PracticePreferences.kt [PipelineQuestionCountSetting] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [PipelineModeOption] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/pipeline/PipelineScreen.kt [PipelineChoices, PipelineBuilder, PipelineFeedback, PipelineResults] -->
<!-- Verified from: platform/ios/bash-practice/Practice/Pipeline.swift [PipelineSession.countRange, defaultCount, questionCount] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [savedPipelineCount] -->
<!-- Verified from: platform/ios/bash-practice/Views/PipelineView.swift [questionScreen, builder, feedback, PipelineSummary] -->

### Unlock Premium

Premium comes with version 1.2.0 on Android and iOS. The **Premium** screen
opens from:

- **Unlock Premium** in **Docs**, **About**. Once Premium is unlocked, the row
  reads **Premium: Unlocked** and still opens the screen.
- A locked command or guide in **Docs**.
- **Unlock Advanced Topics** at the end of the **Practice** tab, shown only
  with Standard.

The screen lists what the Advanced pack adds and says that Standard keeps
everything you already have. Under **Premium**, tap **Unlock for** followed by
the price from the App Store to buy it, or tap **Restore Purchases** to get
back a purchase made with the same Apple Account. Tap **Done** to close the
screen.

On Android, the price comes from Google Play, and **Restore Purchases** gets
back a purchase made with the same Google account. The screen opens inside the
tab; tap the back button at the top left to close it.

Premium stays with your Apple Account, so it returns on your other iPhones and
iPads. It is checked each time the app opens, and if Apple refunds the
purchase, Premium locks again. A purchase that waits for approval, such as
Ask to Buy, shows **Your purchase is waiting for approval. Premium starts when
it is approved.**

On Android, Premium stays with your Google account, so it returns on your other
Android devices signed in to it. It is checked when the app opens and when you
return to it, and if Google refunds the purchase, Premium locks again. A
purchase that waits for payment or approval, such as a cash payment or a family
member's approval, shows **Your purchase is waiting for payment or approval.
Premium starts when Google Play confirms it.** Real purchases, refunds, and
waiting purchases have not been tested on Android.

<!-- Verified from: platform/ios/bash-practice/Views/UnlockView.swift [UnlockView, purchaseRow] -->
<!-- Verified from: platform/ios/bash-practice/Premium/Premium.swift [Premium.start, refresh, complete, restore, PurchaseOutcome.notice] -->
<!-- Verified from: platform/ios/bash-practice/Views/AppTabs.swift [showsUnlock] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [AboutList] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [unlockAdvancedTopics] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/premium/PremiumScreen.kt [PremiumScreen, PurchaseCard] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/PremiumAccess.kt [PremiumAccess.start, refresh, buy, restore] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/MainActivity.kt [onResume] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [premium_unlock_for, premium_restore, premium_pending, premium_not_subscription] -->

### Read the Privacy Information

1. Tap the **Docs** tab, then tap **Guides**. In version 1.2.0 on Android and
   iOS, tap **About** instead.
1. Under **About**, tap **Privacy**.
1. Read the privacy information. It is available without a network
   connection.

At the end of the privacy information, **Send Feedback** opens the feedback
screen, **Contact Plain Text Office** opens the developer's website, and
**Full Privacy Policy** opens the published policy in your browser.

In version 1.2.0 on Android and iOS, **About** has **Privacy Policy** instead
of **Privacy**. It opens the Bash Practice privacy policy on plaintxtoffice.com
in your browser; the app no longer shows the privacy information itself. On
Android, if no browser can open it, a message under **About** says so.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [guideItems] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [aboutItems, linkFailed] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackIntents.kt [openPrivacyPolicy] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [AboutList] -->

### View Your Progress

This section applies to version 1.3.0. Version 1.2.0 has no progress view.

The **Progress** card on **Home** has a bar and two lines, such as **24 of 68
commands learned** and **Quiz accuracy: 82%**. Before your first quiz answer,
the second line says **No quiz answers yet**. The totals cover the commands
you can use: the core commands with Standard, and the Advanced pack's
commands as well with Premium. Pipeline rounds are not counted.

1. Tap the **Home** tab.
1. Tap the **Progress** card. The **Progress** screen opens.
1. To return, tap the back button at the top left.

The **Progress** screen has these parts:

| Part | What it shows |
| --- | --- |
| **Overview** | The same bar, learned total, and quiz accuracy as the card |
| **By Category** | A bar and a total, such as **3 of 4**, for each category. With Standard, the Advanced pack's categories are left out |
| **Needs Review** | Each command that needs review, with a score such as **1 of 4 correct**, lowest accuracy first. Tap a command to open its page. With none, it says **No commands to review.** |
| **Reset All Progress** | Clears your progress; see [Reset Your Progress](#reset-your-progress) |

The card and the screen change as soon as you mark a command as learned,
answer a quiz question, unlock Premium, or reset your progress.

<!-- Verified from: platform/ios/bash-practice/Views/HomeView.swift [ProgressCard] -->
<!-- Verified from: platform/ios/bash-practice/Views/ProgressScreen.swift [ProgressScreen] -->
<!-- Verified from: platform/ios/bash-practice/Progress/ProgressSnapshot.swift [summary, categorySummaries, reviewCommands] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [ProgressCard] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/progress/ProgressScreen.kt [ProgressScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/ProgressSummary.kt [progressSummary] -->

### Reset Your Progress

**Reset All Progress** clears every command you marked as learned and all your
quiz answers, so you can start over. It cannot be undone.

1. Tap the **Docs** tab, then tap **About**.
1. Tap **Reset All Progress**.
1. When the app asks **Reset all progress?**, tap **Reset All Progress** to
   confirm. To keep your progress, tap **Cancel** on Android. On iPhone and
   iPad, tap **Cancel** if the prompt shows it, or tap outside the prompt.

**Reset All Progress** is dimmed when there is nothing to clear. If the reset
fails, the app says so and your progress is unchanged.

In version 1.3.0, **Reset All Progress** is also at the end of the
**Progress** screen, which you open from the **Progress** card on **Home**.
It works the same way in both places.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [ConfirmDialog, DocsRoute] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/ui/ProgressViews.kt [ResetRow] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/progress/ProgressViewModel.kt [reset] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/CommandListViewModel.kt [reset] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [AboutList] -->
<!-- Verified from: platform/ios/bash-practice/Views/ResetProgressCard.swift [ResetProgressCard] -->
<!-- Verified from: platform/ios/bash-practice/Views/ProgressScreen.swift [ProgressScreen] -->
<!-- Verified from: platform/ios/bash-practice/Progress/ProgressStore.swift [reset] -->

## Settings and Preferences

The app has no settings screen. It remembers the number of pipeline questions
you last chose in **Practice** and uses it the next time you open the app.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeViewModel.kt [PracticeViewModel, stepPipelineQuestionCount] -->
<!-- Verified from: platform/ios/bash-practice/Views/PracticeView.swift [savedPipelineCount] -->

## Importing and Exporting

Not Applicable.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailScreen.kt, platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt, platform/ios/bash-practice/Views/DocsView.swift -->

## Commands and Shortcuts

The app has no keyboard shortcuts. These on-screen controls perform its main
actions.

| Control | Where | What it does |
| --- | --- | --- |
| **Home**, **Practice**, **Emulator**, **Docs** | Tab bar, or side rail on a wide Android window | Switch between the main screens |
| **Practice**, **Emulator**, **Docs** cards | **Home** | Open that tab |
| **Progress** card | **Home** (version 1.3.0) | Opens the **Progress** screen |
| **Send Feedback** | **Home**; **About** under **Guides** in **Docs** (**About** in **Docs** in version 1.2.0) | Opens the feedback screen |
| **Commands** / **Guides** | **Docs**, at the top | Switches between the command library and the guides; version 1.2.0 on Android and iOS adds **About** |
| Search field | **Commands** in **Docs** | Filters commands by name, other spelling, or description |
| Copy button | Command page, guides, quiz feedback | Copies the syntax or an example to the clipboard |
| **Mark as Learned** | Command page | Marks or unmarks the command as learned |
| **Start Quiz** | **Practice** | Starts a quiz with the chosen options |
| **Start Pipeline Quiz** | **Practice** | Starts a round of pipeline questions |
| **Check** | Quiz, **Type the Command** | Checks your typed answer |
| **Check Answer** | Pipeline question | Checks the pipeline you picked or built |
| **Next Question** / **See Results** | Quiz and pipeline questions | Moves to the next question or the results |
| **Close** | Quiz, top left | Leaves the quiz, after asking you to confirm |
| **End Practice** | Pipeline question, top left | Leaves the pipeline round, after asking you to confirm |
| **Run** | **Emulator** | Shows the recorded output of the example you typed |
| **Try an Example** | **Emulator**, top right | Fills in a random example |
| **Clear Screen** | **Emulator**, top right | Empties the emulator screen |
| **Privacy** | **About** under **Guides** in **Docs** (before version 1.2.0) | Opens the privacy information |
| **Privacy Policy** | **About** in **Docs** (version 1.2.0, in place of **Privacy**) | Opens the privacy policy in your browser |
| **Reset All Progress** | **About** under **Guides** in **Docs** (**About** in **Docs** in version 1.2.0); also the **Progress** screen in version 1.3.0 | Clears learned commands and quiz answers, after asking you to confirm |
| **Unlock Premium** | **About** in **Docs** (version 1.2.0) | Opens the **Premium** screen |
| **Unlock Advanced Topics** | End of **Practice**, with Standard (version 1.2.0) | Opens the **Premium** screen |
| **Unlock for** | **Premium** screen (version 1.2.0) | Buys Premium at the price shown |
| **Restore Purchases** | **Premium** screen (version 1.2.0) | Gets back a Premium purchase made with the same Apple Account on iOS, or the same Google account on Android |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [FloatingTabBar, TabRail, HomeScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [SegmentedControl, SearchField, guideItems] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/ui/Components.kt [CodeBlock] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailScreen.kt [LearnedButton] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [practice_start, practice_pipelines_start] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [TypedInput, NavRow, bottomBar] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/pipeline/PipelineScreen.kt [PipelineScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/terminal/TerminalScreen.kt [TerminalScreen, TerminalTools] -->
<!-- Verified from: platform/ios/bash-practice/Views/HomeView.swift [HomeView] -->
<!-- Verified from: platform/ios/bash-practice/Views/EmulatorView.swift [EmulatorView] -->
<!-- Verified from: platform/ios/bash-practice/Views/PipelineView.swift [PipelineView] -->
<!-- Verified from: platform/ios/bash-practice/Views/UnlockView.swift [UnlockView] -->

## Your Data Files

The app keeps its records inside its own storage on your device. You do not
open or edit these records by hand, and the app does not show their location.

| Data | Where it is stored | Can you edit it? |
| --- | --- | --- |
| Command library | Included with the app | No |
| Learned commands and quiz answers for each command | The app's private storage on your device: the `progress.db` database on Android and `progress.json` on iPhone and iPad (see below) | No; change it through the app |
| The number of pipeline questions you last chose | The app's settings on your device | No; change it in **Practice** |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/di/AppModule.kt [database, Room.databaseBuilder "progress.db"] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/CommandProgress.kt [CommandProgress] -->
<!-- Verified from: platform/ios/bash-practice/Progress/ProgressFile.swift [fileURL] -->

To remove your learned commands and quiz answers, use **Reset All Progress**
(see [Reset Your Progress](#reset-your-progress)). On Android, clearing the
app's storage in Android Settings or uninstalling the app also removes them.
Device backups may keep earlier copies. The app has no user-visible log files.

<!-- Verified from: dev-docs/website/privacy_page.md [What the app keeps on your device] -->
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [android:allowBackup] -->

On iOS, the app saves learned commands and quiz answers in `progress.json` in
its Application Support folder, which iCloud and computer backups of the device
include. If that file cannot be read when the app opens, the app renames it
`progress.corrupt.json`, replacing any earlier copy, starts with empty progress,
and shows **Saved progress was reset** once. Deleting the app removes both
files from the device; earlier backups may still hold older copies.

<!-- Verified from: platform/ios/bash-practice/Progress/ProgressFile.swift [load, corruptCopy, fileURL] -->
<!-- Verified from: platform/ios/bash-practice/BashPracticeApp.swift [AppContent] -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Start Quiz** is unavailable. | The chosen **Practice** selection has no commands, such as **Needs Review** before you have missed any questions. | Choose **All Commands**, **Not Yet Learned**, or a category. |
| A quiz has fewer questions than you chose. | The selection has fewer commands than the **Questions** value. | Choose a larger selection to get more questions. |
| A typed answer that looks right is marked wrong. | Typed answers are case-sensitive, or the keyboard changed a character. | Type the command exactly as bash expects it, usually in lowercase. |
| The emulator lists examples instead of showing output. | It knows the command but has no recorded output for those arguments. | Tap one of the listed examples, then tap **Run**. |
| The emulator says what you typed is not in the command library. | The first word is not one of the app's commands. | Look up a command in **Docs** and type one of its examples. |
| **Couldn't update progress** appears on Android, or **Couldn't save progress** on iOS. | The learned status could not be saved. | Tap **OK** and try again. Your progress was not changed. |
| **Couldn't save your answer** appears during a quiz. | The answer could not be recorded. | Tap **OK** and continue. That question's result was not recorded. |
| **No email app was found. Use the contact page instead.** | No app on the Android device can open the feedback email. | Tap **Use the contact page instead**, or install an email app. |
| **No app was found to open the link.** | No browser on the Android device can open the developer's website. | Install or enable a web browser, then try again. |
| In iOS version 1.2.0, the **Premium** screen says **The App Store is not available right now.** | The app could not get the price from the App Store. The device may be offline. | Check the connection, then tap **Try Again**. The rest of the app works as before. |
| In iOS version 1.2.0, **No Premium purchase was found for this Apple Account.** appears after **Restore Purchases**. | Premium was bought with another Apple Account, or not at all. | Sign in to the App Store with the Apple Account that bought Premium, then tap **Restore Purchases** again. |
| In iOS version 1.2.0, **Your purchase could not be verified. Tap Restore Purchases to try again.** appears. | The App Store's record of the purchase failed the app's check, so Premium stays locked. | Tap **Restore Purchases**. |
| In Android version 1.2.0, the **Premium** screen says **Google Play is not available right now.** | The app could not get the price from Google Play. The device may be offline, or Google Play may be missing or signed out. | Check the connection and that the Play Store app is signed in, then tap **Try Again**. The rest of the app works as before. |
| In Android version 1.2.0, **No Premium purchase was found for this Google account.** appears after **Restore Purchases**. | Premium was bought with another Google account, or not at all. | Switch the Play Store app to the Google account that bought Premium, then tap **Restore Purchases** again. |
| In Android version 1.2.0, **Your purchase could not be verified. Tap Restore Purchases to try again.** appears. | Google Play's record of the purchase failed the app's check, so Premium stays locked. | Tap **Restore Purchases**. |
| On iOS, **Saved progress was reset** appears when the app opens. | The saved progress file could not be read, so the app kept it as `progress.corrupt.json` and started with empty progress. | Tap **OK**. Learned commands and quiz answers you add from now on are saved as usual. |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/practice/PracticeScreen.kt [canStart, practice_nothing_to_review] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Quiz.kt [QuizBuilder.makeQuestions] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [Command.matches] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/terminal/TerminalScreen.kt [TerminalHistory] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/detail/CommandDetailScreen.kt [SaveFailedDialog] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/quiz/QuizScreen.kt [SaveFailedDialog] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackScreen.kt [FeedbackError] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [feedback_no_email_app, open_link_failed] -->
<!-- Verified from: platform/ios/bash-practice/Views/EmulatorView.swift [EntryView] -->
<!-- Verified from: platform/ios/bash-practice/BashPracticeApp.swift [AppContent] -->
<!-- Verified from: platform/ios/bash-practice/Progress/ProgressFile.swift [load] -->
<!-- Verified from: platform/ios/bash-practice/Views/UnlockView.swift [purchaseRow] -->
<!-- Verified from: platform/ios/bash-practice/Premium/Premium.swift [restore, PurchaseOutcome.notice] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [premium_store_unavailable, premium_notice_nothing, premium_notice_unverified] -->

## FAQ

### Does the app run bash commands?

No. The app does not run bash commands or connect to a shell or server. The
**Emulator** shows recorded output for the examples in the app. Try commands
for real in a terminal on Linux, macOS, or another system with bash.

<!-- Verified from: dev-docs/website/privacy_page.md [Internet] -->

### Do I need an internet connection?

No. The command library is included with the app, and answers are checked on the
device. **Contact Plain Text Office**, **Use the contact page instead**, and
**Full Privacy Policy** (**Privacy Policy** in version 1.2.0) open your
browser. **Send by email** on Android, and
**Report a Problem** and **Suggest a Feature** on iOS, open your email app.

In iOS version 1.2.0, buying Premium or restoring a purchase needs a
connection to the App Store. Once unlocked, Premium works without a
connection.

In Android version 1.2.0, buying Premium or restoring a purchase needs a
connection to Google Play. Each time the app opens, it asks the Play Store app
on the device whether Premium was bought; this has not been tested without a
connection. Google's billing software, which is part of the app, uses the
internet to reach Google. The app itself sends nothing to Plain Text Office.

<!-- Verified from: platform/android/app/build.gradle.kts [libs.billing.ktx, which adds the INTERNET permission] -->
<!-- Verified from: dev-docs/website/privacy_page.md [Internet, Purchases] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackIntents.kt [openContactPage, openFeedbackEmail, openPrivacyPolicy] -->
<!-- Verified from: platform/ios/bash-practice/Views/FeedbackView.swift [FeedbackView] -->
<!-- Verified from: platform/ios/bash-practice/Premium/Premium.swift [Premium] -->

### Does capitalization matter in typed answers?

Yes. Bash treats `ls` and `LS` as different names, and so does the quiz.
Spaces before and after your answer are ignored.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [Command.matches] -->

### What is the difference between a builtin, a program, and an operator?

A shell builtin, such as `cd`, is part of bash itself. A program, such as
`grep`, is a separate file that bash finds and runs. An operator, such as `|`
or `>>`, is not a command at all: it tells bash how to connect commands or
where to send their output. The command's page shows which kind each entry is.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [CommandKind] -->

### How does a command get into Needs Review?

A command joins the **Needs Review** choice on the **Practice** tab after you
miss it at least once and your correct answers for it fall below 70%. It
leaves when your accuracy for it reaches 70% or more. In version 1.3.0,
the **Progress** screen lists these commands under **Needs Review**.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/CommandProgress.kt [needsReview] -->

### Does the app collect analytics or require an account?

No. This version contains no developer-run analytics, advertising, or account
service. In iOS version 1.2.0, Premium is sold through the App Store, which
handles the purchase with your Apple Account; the developer receives no
payment details. In Android version 1.2.0, Google Play handles the purchase
with your Google account in the same way.

<!-- Verified from: dev-docs/website/privacy_page.md [Purchases, Crash reports] -->
<!-- Verified from: platform/ios/bash-practice/Premium/Premium.swift [Premium] -->

## Feedback

To report a bug or request a feature, email
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com), use the
contact page at <https://plaintxtoffice.com/contact/>, or use the feedback
screen in the app:

| Platform | How to open feedback |
| --- | --- |
| Android | On the **Home** tab, tap **Send Feedback**. Or open **Docs**, tap **About**, and tap **Send Feedback**. In version 1.1.0, tap **More options** (three dots) at the top right of any tab, then **Send feedback**. |
| iOS | On the **Home** tab, tap **Send Feedback**. Or open **Docs**, tap **About**, and tap **Send Feedback**. In version 1.0.0, tap **More options** on any tab, then **Send Feedback**. |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/home/HomeScreen.kt [FeedbackPill] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/docs/DocsScreen.kt [guideItems] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackIntents.kt [FEEDBACK_ADDRESS, openContactPage] -->
<!-- Verified from: platform/ios/bash-practice/Views/HomeView.swift [Send Feedback] -->
<!-- Verified from: platform/ios/bash-practice/Views/DocsView.swift [Send Feedback] -->

### Send Feedback from the App

On Android:

1. On the **Home** tab, tap **Send Feedback**.
1. Choose **Bug report** or **Feature request**.
1. Describe the problem or idea in **Details**.
1. Tap **Send by email**. Your email app opens with a draft to
   `feedback@plaintxtoffice.com`, or to `support@plaintxtoffice.com` in version
   1.1.0 and earlier.
1. Review the draft and send it from your email app.

The draft includes what you typed plus the app version, Android version, and
device model. It never includes your learned commands or quiz answers. Nothing
is sent unless you send it. **Send by email** is unavailable until you type
some details. If you have no email app, tap **Use the contact page instead**
to open the developer's website.

On iOS, tap **Send Feedback** on the **Home** tab. **Report a Problem** and
**Suggest a Feature** open a new email to `feedback@plaintxtoffice.com`
(`support@plaintxtoffice.com` in version 1.1.0 and earlier) in your mail app,
and **Contact Plain Text Office** opens the contact page.

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackScreen.kt [FeedbackRoute, FeedbackScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/feedback/FeedbackIntents.kt [FEEDBACK_ADDRESS, openFeedbackEmail, deviceSummary] -->
<!-- Verified from: platform/ios/bash-practice/Views/FeedbackView.swift [FeedbackView] -->

## Glossary

| Term | Meaning |
| --- | --- |
| Advanced pack | The commands, pipeline questions, and guides that Premium adds in version 1.2.0 on Android and iOS. |
| Also written as | Another spelling bash accepts for the same command, such as `.` for `source`. |
| Emulator | The tab where you type an example from the app and see its recorded output. Nothing you type is run. |
| Learned | A command you marked with **Mark as Learned**. |
| Needs Review | Commands you missed at least once and answer correctly less than 70% of the time. |
| Operator | Symbols such as `\|`, `>`, or `&&` that join commands or redirect their input and output. |
| Pipeline | Commands joined with `\|` so that each one works on the output of the one before it. |
| Premium | A one-time purchase, added in version 1.2.0 on Android and iOS, that adds the Advanced pack. |
| Program | A command that is a separate file on the system, such as `grep`. |
| Redirection | Sending a command's input or output to or from a file instead of the screen. |
| Shell builtin | A command that is part of bash itself, such as `cd`. |
| Shell keyword | A word with a special meaning in bash's grammar, such as `if` or `for`. Part of the Advanced pack. |
| Standard | The app without Premium. |
| Syntax | The pattern for running a command, with its common options. |

<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/Command.kt [CommandKind, Command] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/domain/CommandLibrary.kt [REDIRECTION entries] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/data/CommandProgress.kt [needsReview] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/bashpractice/feature/terminal/TerminalScreen.kt [TerminalRoute] -->
