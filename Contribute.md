<h1 align="center">
    CONTRIBUTE
</h1>

---

## Table of Content

1. [General](#general)
2. [Code Format](#code-format)
3. [Git Commit Format](#git-commit-format)

---

## General

> TL;DR: Be kind to each other

1. **Do**
   * **_Be respectful_**: Treat all individuals with respect, regardless of their background, identity, or opinions.
   * **_Be inclusive_**: Welcome and include diverse perspectives, experiences, and ideas.
   * **_Be understanding_**: Seek to understand differing viewpoints and engage in constructive discussions.
   * **_Be mindful_**: Be mindful of the impact our words and actions have on others in the community.

2. **Don't**
   * **_Harassment_**: Any form of harassment, discrimination, or offensive behavior is unacceptable and will not be
     tolerated.
   * **_Trolling_**: Deliberate and disruptive actions or comments with the intent to provoke or offend others.
   * **_Hateful speech_**: Use of derogatory or offensive language, slurs, or personal attacks.
   * **_Spam_**: Posting irrelevant or unsolicited content, including excessive self-promotion.

## Code Format

> Some of the code formats are included in the source code and can be loaded if you are using **_IntelliJ IDEA_**

1. Use spaces for indent (4 spaces). Tab indent will be rejected at PR.
2. Follow as close as possible to the existing code style and conventions.
   * Check out files in **_idea/_** folder for details  
3. Be sure to write clear and concise code and documentation.
   * Do NOT build a pyramid (at most 3 nested statements are allowed).
   * Use easy to understand naming schemes
     - Capitalize first character of a word (except for the very first) if name contains multiple words
     - Abbreviation: **_err_** stands for "**_error_**", do not name it **_e_**
   * A function/method should only do ONE job. 
   * A class is an idea of all functions/methods inside of it.
4. If you're adding new features or make significant changes, consider adding relevant tests.
5. If you're fixing a bug, please provide steps to reproduce the issue if applicable.

## Git Commit Format

1. Keep the history as linear as possible.
2. Avoid combining multiple classes to one commit.
3. A commit is only about one change inside the class.
4. If one change requires update in multiple classes, then multiple classes in one commit is allowed, but concise commit message is required.

