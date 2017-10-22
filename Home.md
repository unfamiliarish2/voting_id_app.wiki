Projects
1. General Functionality
    i. User 
        a. User can go to home page and create an account, which takes a unique username (enforced), and a password (twice input), and optionally an email and/or phone number for recovery, and also for ease of contact later
        b. If user provides an email or phone number, then send verification message to confirm those contacts are valid 
            - what functionality changes if the user is never verified?
        c. If user doesn't provide an email or phone number (and optionally if they do), have them fill out recovery questions?
        d. If user forgets password or username, generic recovery steps: send a reset link to the verified email, or do that two-factor thing (text message with code, etc?) to help them get back into their account 
        e. Create user profile page, where they can update their account information, change their recovery email/phone number (with extra verification step?), set a photo?, etc
            - Do we want to record information like gender, age, real name, etc? Probably not?
            - How much of this information do we want to expose, if not logged in as an admin? Literally just anonymous location, or also First Name (etc?)
        f. Generically set security up so that users can't access most pages unless signed in
        g. Create separate account types: general user, admin, where admins are coordinators at non-profits who need to be able to log in, vett folks, and match them
            - General users shouldn't have access to the vetting tool
        h. Automate sending emails
            - Creating account/verifying email
            - Letting person know that they successfully submitted as a helper/request
            - Letting person know if they've been matched
            - Sending receipt to keep paper trail of sending money
        i. Is there other user sign-on functionality that we want?
    ii. Access
        a. If user not logged on, what can they see?
            - Can see the landing page
            - Can see About Page describing what we're doing
            - Can see statistics by state and city potentially, describing number of folks asking for help and offering help. Also info about which local orgs to contact by city and state
    iii. Database design
        b. What all does this need to contain?
            - User information (subclass of admins)
                - Do we want to similarly restrict admins by state or by city? If so, why? and in what capacity?
                - Should keep track of how many people a user has helped, and in what capacity
                - When signing up, should user need to answer a handful of questions explaining why they're asking for or offering help? Would this maybe turn people away?
                - When signing up, should encourage a user to provide social media links, or references (from non-profits, etc), to help with vetting
                - Should we ask about political affiliation, and allow the user to mark a preference for only wanting to be helped by folks with similar affiliations? Is this a potentially dangerous direction to go in?
                - Do we want to offer Spanish-only stuff? (i.e. a translation of the site in Spanish) Would this also look like matching Spanish-speaking volunteers with askers? What else would this entail?
            - Info about the orgs handling/helping with the vetting
            - Helper/asker information, what type of help they need/have, location, times, how far they're willing to travel
            - Vetting sub-tool shouldn't need extra classes/attributes, but should instead just read, filter, and display candidates to be vetted
                - Should have a field indicating that a candidate has yet to be vetted, is currently being vetted, or has passed, or failed
            - Anything else?
2. Voting ID Main Functionality
    a. Once user has signed up they go to a simple page asking if they need help or can offer help
    b. Decide on what the types of help to be offered are: carpooling, giving money (directly?), childcare, etc
        - We should reach out to one of the abortion social support networks and ask how they navigate this
        - Leave an option for "Other" and the ability to describe their other offer or ask for help
    c. User submits with city, state, whether they want to be contacted directly or only through the application, and whether they're asking or helping
        - Next screen loads according to whether they're asking or helping (do we need another screen? Could we do this all on one page?)
        - If asking, user selects from a list of choices detailing their asks, or fills out an other option
        - If helping, user selects from a list of choices detailing their helps, or fills out an other option
        - Periodically we should look through the others, and see if we should create new categories matching common others
3. Vetting Main Functionality
    a. Admin can log in, and can either see all candidates to be vetted, or just a subset for which they have access (maybe by state, by city, or by users which have signed up specifically to be helped through/by a particular org)
    b. Admin can view the candidates, read questions that the candidates have answered, follow links out to their social media pages, and potentially call references 
    c. They can add comments to a candidate (logged with admin username and timestamp), and can mark the candidate as in progress, etc
4. Interactive Map Graphics
    a. This can originally be handled with just a chart. We're going to be hopefully providing this for the whole United States, but very likely won't be for more than half the States (since looking at the following link shows that less than 10 have strict ID laws, but 23 have non-strict ID laws:
    https://en.wikipedia.org/wiki/Voter_ID_laws_in_the_United_States)
        - Chart should be built dynamically and show the State Name, the number of folks helped, the number of folks who helped, the number of folks who still need help, and the number of folks available to help
        - Clicking on a State/row should provide a drill-down which shows a similar breakdown, but now by city
        - The point of this is to help spread out help from city to city (in case we need a lot of help for City A, and have a surplus of helpers from nearby City B)
5. Documentation
    a. Description/elevator pitch of the app for the landing page (and about page)
    b. Details about Voting ID laws nationwide
    c. Optional history around voting access
    d. Email content (either for reminders or for correspondence with orgs)
6. Decisions 
    a. How to we want to handle money? Do we want to set up a Paypal that can receive funds, in case someone wants to donate $5, which probably won't be enough for one person?
        - Are there laws around receiving and distributing money?
        - Should we keep a paper trail around sending money directly to folks, partially to cover ourselves in case we get questioned, and partially for statistics?

