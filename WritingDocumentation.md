# Writing Documentation

## Introduction

### Purpose

### Scope

### Reference

* Sun06 Read Me First!: _A Style Guide for the Computer Industry, Second Edition_ By Sun Technical Publications ISBN: 0-13-142899-3 Publisher: Prentice Hall
* Number the freaking section, so that it is easier to reference them....
* Use first-level headings for the broadest summaries, and become more specific as you progress to fourth-level headings(Sun06, ch2).
* Do not go beyond fourth-level headings. If you have additional topics to cover beyond fourth-level headings, restructure the text.
* Try to have at least two headings at each level.

## Online documentation

(Sun06, ch4)

* Determine how much control to give readers.:  When planning your online document, decide how much control readers should have over the sequence of topics or the paths that they can follow. Consider the purpose of your document, the scope and complexity of your technical content, and the skill level of your audience with online media.
* Provide links that anticipate readers' needs.: Provide links that are embedded in the text and that point to other relevant content in the document. Also provide links in a jump list. See "Use Jump Lists" on page 97 and "Writing Jump Lists" on page 41. For guidelines on writing link text, see Chapter 5
* Use an easy-to-follow, meaningful structure.:  If your document requires many clicks to find the information readers seek, rethink its structure.
* Note -- Do not describe how to navigate in your online document unless it has truly unusual features or you anticipate that many inexperienced online readers will use your document.

### Structure

| Structure | When to Use |
| --------- | ----------- |
|Hierarchy |Use for a large number of layered topics that are linked together. This structure organizes content at the section level.|
|Inverted pyramid |Use for text within individual sections. This structure organizes content at the paragraph level and sentence level.|
|Table |Use when each topic contains the same subtopics. This structure typically organizes content at the paragraph level.|
|Flow diagram |Use for high-level overviews to show how topics or groups of tasks or procedures are related.|
|Task map |Use for task-based information to give users quick access to step-by-step instructions.|

* Hierarchy: In an online document organized by hierarchy, high-level generalities and overviews offer a preview of what lies below. Levels within hierarchies can be based on importance, frequency of use, or complexity.(Sun06, ch4,p4)
  * %T% Be careful not to create too many hierarchical levels that bury important information.
* Inverted Pyramid: When organizing by inverted pyramid, you place the conclusion and a short summary of the main ideas at the beginning of the topic. The details follow in decreasing order of importance. Readers can digest the main points even if they stop reading before reaching the end of the document.
  * Use clear, meaningful headings or lists at the beginning of a topic.
  * Create separate paragraphs or topics to emphasize important points.
  * Do not bury your main point in the middle of a paragraph or topic.
* Table: Tables are an effective way to compare facts and enhance reader comprehension.
  * However, tables with many rows and columns can be difficult to read and display online.
  * Make online tables short and simple to improve online readability and reduce load time.
  * If readers are likely to print a table for future reference, make sure that the table does not run off a printed page.
  * Use phrases rather than sentences to eliminate unnecessary text. Use abbreviations as necessary. However, do not omit articles where they are needed.
  * Consider using a table instead of a bulleted list for long lists with repeating elements.
* Flow Diagram: Use clickable flow diagrams to direct readers through related topics.
  * For instance, you can use flow diagrams to lead readers through a complex task consisting of multiple procedures.
  * Links can take readers to step-by-step instructions for each procedure.
* Task Map: Task maps organize task-based information for users who need fast access to procedures.
  * You can organize individual tasks into a task map that lists either of the following:
    * Required, sequential procedures related to a complicated task
    * Optional procedures related to a particular topic, such as "Maintaining a Printer"
  * A task analysis can help you determine which tasks are best grouped. Ideally, include on your analysis team users who perform these tasks.

#### Writing Short, Self-Contained Topics

Write topics that minimize screen readability problems and that help readers find needed information quickly. Follow these guidelines:

* Divide text into self-contained, linked topics: Ideally, each topic explains its content without making assumptions about previous topics.
  * Links to overviews or other explanatory information can help readers who need more background.
  * Make each topic clearly focused and coherent so that it answers one question about one subject for one purpose.
  * Try writing a single question that the topic is meant to answer. Then, judge whether the content in that topic fully answers that question.
  * repeat contextual information within each topic when needed. Contextual information helps orient readers so that they know what the current topic is and how it fits within the larger document structure.
  * label the topics with meaningful headings and subheadings
* Keep topics short: Online topics can be quite short. However, just one or two short sentences probably do not justify splitting off the text into a separate topic.
* Focus on the structure of content, not on how formatting render online: many subheadings make text more scannable for readers scrolling through a document. Subheadings also help readers more easily locate specific information in a clickable table of contents.
* Include transitions within each topic:

#### Constructing Scannable Paragraphs, Headings, and Lists

* Write clearly and simply: Short, uncomplicated sentences are especially important online because reading text on a screen is slower than reading printed text.
  * Use simple declarative and imperative sentence structures.
  * Use active voice
  * present tense
  * concrete, meaningful words %X% isn't this the same as 'Condense text'?
  * Use terms consistently.
* Keep paragraphs short:
  * Limit each paragraph to one idea.
  * Make the topic sentence the first sentence in each paragraph.
  * Emphasize main points.
  * Keep paragraphs from three to five sentences long.
  * Limit paragraphs to 75 words or fewer.
  * StandardParagraph
* Condense text; Write concisely and eliminate unnecessary material: you need to know not only what readers need, but what they do not need
  * Do not include unnecessary definitions and explanations, or information that is too technical for readers' needs.
  * Eliminate "nice to know" or overly detailed information.
  * Avoid flowery language, such as "great" and "amazing," buzzwords, and unsupported claims.
  * Eliminate introductory text that repeats the content in the headings.
  * Avoid writing introductions to figures or tables that repeat the figure or table caption.
  * Omit redundant figure callouts.
    * or other screen features that already have a self explanatory name. E.g. Delete, Copy etc.
  * Do not duplicate instructions on how to use a graphical user interface (GUI).
    * If the instructions are available in online help, do not repeat them
  * If possible, perform informal usability testing to see how readers use the online document and whether you can eliminate certain types of content.
  * Do not make text so short that it seems "dumbed down," choppy, abrupt, confusing, or incomplete. You do not want to sacrifice content, readability, quality, tone, or flow.
  * if topics can be read in any order, you might need to link to or repeat some information to provide sufficient context for readers.
    * Use links to make text seem shorter
    * Replace text with tables, charts, and figures, when possible.
* Write meaningful headings and subheadings: Write as a short, precise abstracts of their associated content
  * Headings are often displayed out of context in a search results list or bookmark menu.
  * To construct scannable headings, follow the guidelines in "Headings"
  * Avoid starting headings with articles or with a technical term that begins with a lowercase letter(Sun06, ch2).
  * Do not repeat the exact text of higher-level headings in subheadings, or the text of chapter titles in section headings.
  * Include some text before the initial first-level heading in a chapter.
  * Some documentation groups add qualifiers to headings and subheadings to identify the type of information that is contained in a section, such as overviews, tasks, and reference material.
    * If you use qualifiers, do so consistently within the documentation set.
    * Booting a System (Overview)
    * Shutting Down a System (Tasks)
* Use bulleted lists: Bulleted lists are ideal for online documents because they emphasize information in a concise format that encourages scanning.
  * Use bulleted lists to break up long paragraphs.
  * Use more lists online than you would on a typical printed page.
  * Avoid having more than nine items in a list.
  * Use concise phrases.
    * Concise phrases are easier to scan than complete sentences.
  * Write the first sentence as a concise summary if a list item consists of two or more sentences.
* Use jump lists: A jump list provides a clickable list of topics that helps readers scan and navigate in an online document.
  * The contents within a chapter or section
  * All procedures, including those that are part of a long, complex task
  * A list of related topics that are typically cross-referenced in print documents
  * When you create a jump list, consider; briefly explaining the content of each list item so that readers can decide which links to traverse
    * Emphasize key words and phrases in bold.

 | Incorrect | Correct | Comment |
 | --------- | ------- | ------- |
 |Introduction|Sun Fire V880 Features|Make sure that the heading summarizes the specific information that is discussed in a  section.|
 |Front Panel|Front Panel Features|Make sure that the heading summarizes the specific information that is discussed in a  section.|
 |Authentication|Administering System Authentication Options|Reflect the reader's perspective rather than your own.|
 |ChorusOS 4.0 Supported Features|ChorusOS 4.0 Features|Keep headings short but as meaningful as possible.|
 |Elements of Netra High Availability|Netra High Availability Features|Place the most important words first.|
 |||If a heading level includes gerunds (for example, "Opening," "Installing"), try to write all other headings in the chapter at that same level using gerunds.|
 |Restoring the Operating System, Disaster Recovery With Autochanger, Recovery With a Standalone Drive|Operating System Disaster Recovery, Autochanger Disaster Recovery, Standalone Drive Disaster Recovery|Try to use parallel construction when writing headings at the same level.|
 |||Repeat the subject in the first sentence of the paragraph following a heading, rather than using a pronoun to represent the subject.|
 |This tests the system's ability to...|The remote digital loopback test examines the system's ability to...|&lt;Level2Head&gt;Remote Digital Loopback Test|
 |Use this to change directories.|Use the cd command to change directories.|&lt;Level2Head&gt; cd|

#### Preserving Context in Online Documents

* Make few assumptions about reading order: In an online environment you can not know how the reader arrived at this point, the path they took, the knowledge they read.
* Offer contextual cues: Contextual cues help readers understand where the information belongs within the larger structure of the document.
  * to indicate that information under a third-level heading is a subtopic of a second-level heading, you could write the subtopic heading to reflect this relationship.
  * If sequential order is important, give readers a sense of what comes before and after a topic.
* Give the precise location of related information:
  * Use "next," "following," or "previous" if the information is contained in the same topic.
  * Name the item.
    * For example, instead of using the text "in the following section," you can name the section by using the text "Modifying a Group."
  * Link to the information.
* Use pronouns carefully:
  * The antecedents of "this" and "it" are often unclear, especially online. Pronouns that are too vague also cause problems for translators.
