# Overview

The CMES project consists of a multi-application process which delivers continuing medical training information to people in low-resource locations. The SkillRX project will deliver a new, fully tested application which will replace the existing CMES Admin Panel, which is the content management portion of the system. Delivery of the application will include migration of all data from the previous CMES Admin Panel  with no disruption to the functioning of downstream applications.

There are three applications involved in this process.

(We are still in the process of working out requirements for some of the interactions between the applications. The requirements below have notes to indicate any areas of uncertainty.)

## SkillRX (formerly CMES Admin Panel)

Users representing medical training providers log into SkillRX. They create a Topic, mark that Topic as being in a particular language, upload individual Training Materials which are associated with that topic, and tag the topic for search purposes.

Training materials are media files which are uploaded to Azure storage and organized in folders by language. 

## XML Builder
[The XML Builder](https://github.com/techieswithoutborders/xml_generation) constructs XML files describing the uploaded topics, resources, and taggings. The app prepares a set of xml files for each language:
* providers
* new topics
* top topics
* tags
* tags and titles

Training material media files are referenced in the XML by file name only, with no path.

The XML files are placed in the same Azure storage blob and organized by language alongside the media files. SkillRX will be taking over the responsibility of building those XML files and placing them in the correct locations.

## CMES Pi
[The CMES Pi application](https://github.com/techieswithoutborders/cmes_pi_builder), running on a Raspberry Pi or another device, downloads the XML files, parses them, and downloads the training material media files. It then presents an interface which allows local health providers to find and view the topics and their related training materials. Subsequent downloads get only new or updated files. The process is designed to make the best of limited internet access and to allow full access to topics and materials when the internet is unavailable.

The CMES Pi app is currently in use at locations around the world.

# Core Rails App Decisions
* Most recent version of Rails
* Use defaults unless there’s a good reason to differ, including asset setup, rails views, Hotwire, etc.
* Install DartSass (the “CSS” option when creating the app; do not use the Boostrap option, which would install Yarn)
* We are using bootstrap but installing it separately

# Data Architecture
We will provide a link to a full ERD soon, including field details where appropriate. For now, this diagram includes images of Table diagrams with the relevant sections.

Changes in architecture internal to the application may be masked by interfaces with existing downstream applications; a core goal is for us to build this app well while minimizing changes to the downstream apps. Ideally we will not require _any_ changes to those apps.

Key changes from existing CMES architecture:
* naming conventions will follow Rails conventions, so field and table name changes will have to be accounted for when scripting data migration from the existing app.
* Authors no longer exist
* Regions are a model (providers can have many regions)
* Languages are a model (topics must have a language)
* States are enumerables

## Topic
Topics are the content heart of the app. Along with their related file uploads, they represent the training materials that are uploaded by providers and delivered to users.
* Belongs to Language
* Belongs to Provider
* Has many taggings (dependent on specifics of tagging solution TBD)
* Has many Training Resources

_Table diagram, including fieldnames from import:_

![Screenshot 2025-01-26 at 8 40 34 PM](https://github.com/user-attachments/assets/78b22eaa-17cb-4271-8060-7512d770beab)

Topics may be archived (see notes on schema). Archival will take the place of deletion in the UI. Actual deletion will only be available to admins and the UI for admins will clearly distinguish between archival and deletion.

Admins have access to all topics. (this is not settled; admins may end up limited to managing providers, users, and their association)

Other users can do everything except delete (they can archive) topics related to their provider.

Changes from existing application:
* Topic volume and issue are no longer needed. Users do not need this or have awareness of it.
* Topic Counter also appears to be defunct (need to confirm).
* Category ID also appears to be defunct (need to confirm).
* Authors are defunct
* Multiple changes to key created field

The two fields storing the creation month and year will be a single date field (Name TBD).  (need to confirm) Created_months in the existing app are mapped in English and Spanish and stored as strings, so we will need to check on the reason for this to make sure they do not meet a need we do not understand.

## Training Resource

Our requirements previously had training resources as their own model with one attached file each. After further discussions with stakeholders, we are simplifying this.

Training resources are simply a has_many_attached on Topics.

These documents are stored in a folder in the Azure blob based on their topic's language. See the language requirements for how we compute the folder name. The path comes down to:
* "[environment-specific route]/[file share folder determined by language]/assets/[topic_id]_[filename_with_extension]"

Filenames will have topic.id and an underscore prepended to prevent filename collisions. It is less likely but still possible for an editor to upload two files with the same name to the same topic. We should continue to validate for filename uniqueness using the filename that includes the topic. However, we no longer need the file_name_override field.

Size limits on files are TBD, but we should go ahead and set reasonable limits during our initial development. Since this is in support of getting these media files to machines in low-resource areas where internet may be slow, unreliable, and expensive, we should aim for a balance of limiting file sizes and maintaining quality.

Should support standard content types and prohibit dangerous content types:
* Standard image types: GIF, PNG, JPG, JPEG, SVG (WEBP and AVIF?)
* Video: MP4
* Other requirements are not yet established. PowerPoint? Stakeholder has specifically said there will be no Word files, which presumably also means no Excel files.

<s>The current schema for files has only two non-utility functions: connecting a file to a topic and storing the filename. Both of those can be handled via has_many_attached, though special attention would have to be paid to the file names. However, to allow for future flexibility we are going to build this out as a model owned by a topic and using has_one_attached to store each file.</s>

<s>* Belongs to a Topic</s>
<s>* Has one attached [term tbd; the uploaded file] (required)</s>

<s>In the process, we propose two new features:</s>
<s>* individual training resources can be archived. This follows the same requirements as the archival for Topics.</s>
<s>* An optional filename may be entered which will override the file’s actual name in xml (**if necessary once we have determined those requirements**)</s>

<s>If we are using the existing app’s storage structure, we must validate that filenames are unique within the topic language. They currently look for filenames in one of the two language directories. Implicitly, filenames must be unique in context. This is a scalability issue and, if it cannot be changed, it must be enforced: there can be no filenames that are not unique to the folder(s) in which they may be saved.</s>

## Provider

Providers manage their own set of topics. Non-admin users have rights one or more providers. The most frequent use of the app will be users logging in to manage their provider’s topics.
* Has many Topics
* Belongs to Region
* Has many Users

Name must be present and unique.

_Table diagram:_

![Screenshot 2025-01-26 at 8 58 32 PM](https://github.com/user-attachments/assets/23ea61f2-88b7-4836-8bf4-0f68b615b2b7)

Only admins can manage providers.

## Language

Topics and their related files are delivered by language. (See the note about the XML Builder app near the top of this document.) In the existing app, languages are a text field on Topic and there are two languages–English and Spanish, though there is hope of supporting more languages in the future. We’re moving this to a table for consistency, for ease of adding new languages, and for extending information about languages.
* Has many Topics

_Table diagram:_

<img width="368" alt="image" src="https://github.com/user-attachments/assets/4e2b2990-65bd-428a-87b5-6923c9fd15db" />

Seeds will set up these records:
* English <s>(directory name EN)</s>
* Spanish <s>(directory name SP)</s>

<s>If we end up delivering files and XML to shared folders, the language table may store the name of the related folder. The ERD currently reflects that: when admins add a language they will also populate a required field which will be used to determine the folder in which the xml files will be stored.</s>

The Language model will offer a method called file_storage_prefix which will return an empty string for English or, for any other language, the first two characters of the language, capitalized, followed by an underscore. See the media and xml requirements below for usage.

**Requirements for this naming convention are still in flux. Realistically, the app is currently delivering only English and Spanish. We are not likely to deal with a proliferation of added languages, much less with adding a language that happens to begin with the same two characters as another language. This means this naming convention could reasonably hold up. It also means that, for practical purposes, Language could be an enumerable. For that matter, the current app just uses two characters to determine the language. The language table could just have the language name, with a method to return the folder name. Or it could just be an enumerable.**

See [XML Generation application requirements](https://github.com/techieswithoutborders/xml_generation?tab=readme-ov-file#file-paths) for more information about the current application's storage names/locations.

Only admins can manage languages.

## Tagging

Topics can be tagged. The tags are delivered to the CMES Pi app via XML and are integrated into the search feature on that app and in SkillRX. Topics can have multiple tags. The solution should have the usual tagging trimmings (**to be determined during design phase, which is ongoing**, but examples are: autosuggest existing tags, create new tags on the fly, allow multi-word tags, etc.) plus one custom requirement: cognates.

Tags can be related to other tags as cognates. When a tag is added to or removed from a resource, all of its cognates are added or removed as well.

The application will need an admin tool to allow tag management (add, update, delete) with changes to tags reflected on the relevant tagged content.

Tag models are not spelled out in detail in the schema. We have flexibility in choosing our approach to meeting these requirements.

**Unclear Requirement:** The existing application's database allows for tagging of Providers but there appears to be no User Interface. Do Providers also need to be tagged? If so, what is the effect of those tags?

## Users and Sessions

User, session, and authorization needs are fairly straightforward. We will use the new Rails 8 authentication generators.
Has and belongs to many Providers (optional)

There are only two roles for logged-in users: Administrators and Contributors. Users can be contributors for one or more providers (the optional has and belongs to relationship). Administrator status will be a boolean. If a user is not an admin, they must have at least one provider. 

An admin does not have to be associated with any providers. Admins can see all content. (This may change based on further discussions with the stakeholders.)

## Media Storage and Integration

<s>There is a possible disconnect between the standard Rails attachment handling and the requirements of the project, which seem to have resources in particular folders. Basically, we have two sets of requirements:</s>

<s>Files associated with Training Materials will use Active Storage and whatever hosting solution the client chooses (let’s say A3 for now). Initial development of the app can proceed on this front without solving the other side of the requirements.
Delivery of those files may involve synchronizing the active storage records with distinct folders within A3 named based on the language of their contents. Or it may involve providing a means of presenting the files as if they were stored in single folders named after languages but actually storing them in a more structured manner. These requirements are still in flux.</s>

<s>This will be determined by the integration requirements that we still need to work out. Some key questions:</s>
<s>* Can we alter the flow to eliminate the XML Generation app as a middleman? Generating XML directly from SkillRX is something we could easily do, but we do not know enough about the flow through to the Pi to make that determination.</s>
<s>* How does the Pi app find the files from the XML information? Based on the XML file descriptions, it looks like the Pi app knows the where to find the folders and learns the file names from the XML. Is that true? Is that a solid requirement? (This also has potential implications for what happens in the field when new languages are added.)</s>

<s>If we are storing files together in folders, we will need to require unique names when new files are uploaded.</s> (See Training Resources requirements for final requirements on this.)

Because there are devices in the field which depend on the current storage location and structure, we are going to work with the existing storage setup. SkillRX will manage media uploads in directories within the Azure storage blob. The stakeholders will provide credentials to an existing non-production environment during the development phase and we will have access to production when we are ready to launch.

When a topic is archived, we will move its related Training Materials documents to an archival folder. **Stakeholders will provide details on that storage structure.**

During development, local storage will mirror the structure we will use for staging and production, as spelled out in the Language and Training Resources requirements above.

## XML Files

Our app's ultimate deliverables to the end user consist of XML, text, and media files placed in the Azure storage blog and downloaded by the remote devices. See the [XML Generation application](https://github.com/techieswithoutborders/xml_generation) for details. For now, these requirements are only concerned with the "for CMES-PI" files, both current and legacy, and not the legacy USB app files.

We will generate and deliver one set of files for each language, delivered to the root storage path for the environment plus the paths and filenames specified here:
* Legacy XML for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/XML/[language.file_storage_prefix]Server_XML.xml
* Provider XML for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/XML/[language.file_storage_prefix][provider name].xml for every provider
* New topics for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/XML/[language.file_storage_prefix]New_Uploads.xml
* Top topics for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/XML/[language.file_storage_prefix]Top_Topics.xml

These file names and locations follow the patterns described in the [XML Generation application](https://github.com/techieswithoutborders/xml_generation?tab=readme-ov-file#file-paths-for-production).

**We will finish these requirements with the full structure for each file after we receive sample files from the stakeholders.**

## Tag Files

In addition to the XML and the media files, we will deliver .txt files containing tag information.

We will generate and deliver one set of files for each language, delivered to the root storage path for the environment plus the paths and filenames specified here:
* Tag file for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/Tags/[language.file_storage_prefix]tags.txt
* Tags and title file for CMES-Pi: [language.file_storage_prefix]CMES-Pi/assets/Tags/[language.file_storage_prefix]tagsAndTitle.txt

**We will finish these requirements with the full structure for each file after we receive sample files from the stakeholders.**

## Data Import

Final delivery of the working application will include a scripted import of existing application data and media, and an execution plan for migrating to the new application.

Remote devices must be blind to the transition from the former app to SkillRX. The migration must not require the remote devices to resync any content.

We will need access to an up-to-date copy of all data as part of the migration. We will work out details in the execution plan.

We will need access to the existing media file storage in order to migrate the media. Access would also help with some of the questions posed in this document.

### Model Data

Topic ID values should be brought in without change. These are the only ID values referenced in the XML files. Other ID values can change but where possible we should try to maintain them for parity. (**need to confirm**)

We have a set of export files available for use when developing the import scripts. Although these contain obfuscated data, we will not be adding them to the repository. Ask Danny or Sean for the files if you need them.

### Training Resource Documents

Importing the media files associated with topics will be tricky. The existing files in the Azure blob must appear not to have been changed. At the end of the import:
* The Azure blob's media files should appear to be unchanged: they should be in the same place and have the same associated datetimes.
* Those same files should be manageable when editing their topic.