# February 8, 2023 - In-Lab Group Meeting
Member Attendance (Github Username)
- [x] hblow
- [x] hobranan
- [x] VirajCommits
- [x] Kshah10
- [x] TannerLH
- [x] amoghmpanhale

Discussion Notes
<ul>
<li> The deliverables, even more so for CRC and User Stories, need effort to ensure they are good and representative of the problem description.</li>
<li> Divvy up the project work into twos(more or less) and step it up to finish part 2 deliverables by the due date. </li>
</ul>

Goals for Next Meeting
<ul>
<li> Complete all deliverables by the due date in good quality. </li>
<li> Have a meet up outside of the lab to consolidate our thoughts and work on the project. </li>
</ul>



# February 11, 2023 - Out-Of-Lab Group Meeting
Member Attendance (Github Username)
- [x] hblow
- [x] hobranan
- [x] VirajCommits
- [x] Kshah10
- [x] TannerLH
- [x] amoghmpanhale

Discussion Notes
<ul>
Met up to discuss for Project Part 2. Viraj and Harrison worked on CRC cards, Khushi and Brandon worked on UI and storyboard case flow, Amogh and Tanner worked on user stories. We had both small group meetings with our partners and group meetings with all 6 of us present working together to discuss and put together the project part 2 in time.

[Update] Everyone contributed equally!
</ul>

Goals for Next Meeting
<ul>
<li> Complete all Part2 deliverables by the due date in good quality. </li>
<li> Have any Part3 work and/or questions ready for the TA for Wednesday's meeting. </li>
</ul>

# February 15, 2023 - In-Lab Group Meeting (Part2 Deliverable's Feedback)
Member Attendance (Github Username)
- [x] hblow
- [x] hobranan
- [x] VirajCommits
- [x] Kshah10
- [x] TannerLH
- [x] amoghmpanhale

Part2 Deliverable's Feedback Notes
- Need to have realistic data, test cases, and demonstrations. Write “John Doe” or a name of the sort instead of theoretical data.
- Need a way to upload an existing image or a QR code. 
- Need to add a way to show what the QR code is in the location. Additional details on the QR code. It should give some information and a way to save it. Suggestion was to add extra details about the QR code.
- Remove login from implementation. Can keep it in the storyboard but don’t implement it in the project. Doesn’t need authentication. Only needs username identification.
- Contact information needs to be there in the app.
- Should have 3 meeting minutes by now for 3 weeks, a meeting minute for every week
- Don’t need DB connection for QR code in the CRC cards. Merge the connector with the DB class.
- Searching QR code is missing. Need to add it to the CRC cards.
- TA said that we’ve done a good job on the CRC cards.
- Need to work better on organizing the team meeting notes.
- Pay attention to UI test cases. Have 2 people on the UI test cases and people on the UML.

Project Work Allocations
- Group decided to split work as UI/.xml and Backend/.java work; Half of team will work on each type.
- Brandon will work on UI/.xml stuff; Starting with title screen, sign-up page, homescreen, quick-navigation button/fragment, then work forward (in the same manner as the story flow path, e.g.).
- Harrison will work on Backend/.java stuff.

Goals for Next Meeting
- Bring a UML in the next meeting. He needs to see a UML. </li>
- Have any Part3 work and/or questions ready for reading week's meeting (if it happens during reading week).

# February 26, 2023 - Out-Of-Lab Group Meeting
Member Attendance (Github Username)
- [x] hblow
- [x] hobranan
- [x] VirajCommits
- [x] Kshah10
- [x] TannerLH
- [x] amoghmpanhale

Questions Discussed on our Design
- Should Comment be just a string or another model class? How to store in database(subcollection of a document)?
- What should the visual representation of the QR Code be? If we use AI for example how many images should we have prepared?
- General format of the database, should we have Collection of Users who have Codes or something else?
- Are comments local or universal(ie. If 2 people, John and Sam, have scanned the same QR code. If I comment on John's, is the comment local to John's scan or universal to both people).
- How do we include maps SDK, since getting an API key requires an account with billing information?

Project Work Allocations
- Refer to the user story allocation in the project board, there may be new assignees to user stories as weekly meet ups continue(as some do visuals and others work on backend)

Goals for Next Meeting
- Make a database that links to some activity in the application(should be viewable by all members)
- Finish the XML of the application
- Finish starter functionality(ie. activities, classes, etc)

# March 1, 2023 - In Lab Meeting
Member Attendance (Github Username)
- [x] hblow
- [x] hobranan
- [x] VirajCommits
- [x] Kshah10
- [x] TannerLH
- [ ] amoghmpanhale

TA Tips:
- Use constrained layout for XML
- Integrate the user stories(prioritize), it's tough
- if using ai generated images, need at minimum 20 for a decent demo
- Add links to the UML next time, those are important(where a lot of the errors are prone)
- Activities on top, controllers and database in middle, model on bottom(industry standard, don't have to follow but it would be good practice)
- Bundles may be useful(just one possible implementation)
- OpenStreetMap instead of google maps(open maps will be harder to use however, though it's open source and no need to worry about subscriptions)
- If implementation not explicitly described by project description, implementation up to us(QR Code comments for example may be local or universal, up to us)

Goals for Next Meeting:
- Work on integrating user stories into application(since next week is the last meeting with TA get a decent amoutn done)
- Finish the UML diagram

