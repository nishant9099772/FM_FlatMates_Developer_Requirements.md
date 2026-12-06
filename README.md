
# FM | FLATMATES
## Complete Application Features & Functional Requirements
### Developer Handover Document

**Project:** FM | FlatMates  
**Document Type:** Application Features & Functional Requirements  
**Version:** 1.0  
**Status:** Final Initial Requirements  
**Audience:** Full-Stack Developer, UI/UX Designer, QA Team

---

# 1. PROJECT OVERVIEW

FM | FlatMates is an accommodation discovery and flatmate
networking application.

The platform will connect people searching for rooms, flats
and flatmates with people who have available accommodation.

The application should provide:

- Accommodation listings.
- Flatmate discovery and matching.
- Location-based property discovery.
- In-app communication.
- Community and marketplace.
- Subscription-based listing unlocks.
- Property verification and employee approval.
- User profiles and personalised recommendations.

The application must have a modern, professional,
mobile-friendly interface with smooth animations.

# 2. USER TYPES AND ACCESS

The application will support two primary user types.

## 2.1 Viewer

A Viewer is someone searching for accommodation or flatmates.

Viewers should be able to:

- Browse available listings.
- View basic listing information.
- Unlock confidential listing details through a subscription.
- Explore nearby listings on Google Maps according to
  subscription permissions.
- Chat with listers.
- Save favourite listings.
- Compare properties.
- Find compatible flatmates.
- Participate in the community according to paid access.
- Manage their profile and subscription.

## 2.2 Lister

A Lister is someone uploading accommodation listings.

Listers should be able to:

- Create accommodation listings.
- Upload property photographs and videos.
- Add rent, deposit and property information.
- Edit and manage their listings.
- Track listing views and unlocks.
- Receive enquiries and messages.
- Manage property availability.
- Schedule property visits.
- Promote listings.
- View listing approval and verification status.

## 2.3 Account Role Flexibility

The application should support the possibility of one account
using both Viewer and Lister functionality.

A user searching for accommodation should be able to become
a Lister without needing to create another account.

# 3. LOGIN AND AUTHENTICATION

## 3.1 Welcome Screen

- Application name: FlatMates.
- Attractive branded welcome screen.
- Professional logo placement.
- Smooth opening animations.
- Animated screen transitions.
- Modern login and registration interface.

## 3.2 WhatsApp Number Verification

- WhatsApp number verification is mandatory.
- Users must verify their mobile number before accessing
  protected application functionality.
- Verification status must be associated with the account.
- Provide appropriate verification error messages.

## 3.3 Authentication

- Registration.
- Login.
- Logout.
- Account management.
- Secure session handling.

# 4. MAIN HOME FEED

The main feed must display available accommodation listings.

## 4.1 Listing Cards

Each listing card should display:

- Property photographs.
- Listing title.
- Monthly rent.
- Number of rooms.
- Basic description.
- General location.
- Listing type.
- Availability status.

## 4.2 Confidential Information

Before unlocking a listing, users must not see:

- Full property address.
- Restricted contact information.
- Other confidential property details designated
  as subscription-protected.

The full address and protected information should become
accessible only after a successful listing unlock.

The application must not expose restricted information
through public APIs, shared links, search results or
client-side data.

## 4.3 Listing Details

After unlocking, users should be able to access the
permitted confidential listing information.

Additional information may include:

- Security deposit.
- Maintenance charges.
- Electricity and water charges.
- Furnishing status.
- Room facilities.
- Parking availability.
- Balcony.
- Attached bathroom.
- Kitchen availability.
- House rules.
- Move-in date.
- Preferred tenant type.

# 5. SUBSCRIPTION AND LISTING UNLOCK SYSTEM

The application will have listing-unlock packages.

## 5.1 Pricing Model A

| Package | Price | Unlocks |
|---|---:|---:|
| Basic | ₹300 | 5 listings |
| Standard | ₹500 | 10 listings |

## 5.2 Pricing Model B

| Package | Price | Unlocks |
|---|---:|---:|
| Basic | ₹249 | 3 listings |
| Standard | ₹400 | 5 listings |

Both pricing structures have been proposed.
Their allocation to Viewers and Listers must be confirmed.

## 5.3 Unlock Functionality

- Users can purchase an eligible package.
- Every successful listing unlock consumes one credit.
- Already unlocked listings should not consume another
  credit when revisited.
- Display remaining credits.
- Display used credits.
- Display purchase history.
- Show payment success and failure status.
- Provide transaction receipts.
- Show package details clearly.

## 5.4 Subscription Wallet

Include:

- Available unlock credits.
- Used credits.
- Purchase history.
- Transaction history.
- Package details.
- Payment status.
- Remaining validity, if applicable.

# 6. GOOGLE MAPS AND NEARBY LISTINGS

Integrate Google Maps API.

## Features

- Interactive Google Maps interface.
- Display nearby accommodation listings.
- Show rent/price on map markers.
- Open corresponding listing by selecting a marker.
- Display approximate property location before unlock.
- Protect confidential property addresses.
- Provide location-based exploration.

## Premium Access

The map feature is restricted to premium users.

The exact definition of premium membership and its
relationship with listing-unlock packages must be confirmed.

# 7. CHAT SYSTEM

Create an integrated messaging system.

## Features

- Viewer-to-Lister messaging.
- Lister-to-Viewer messaging.
- Conversation list.
- Message history.
- Message notifications.
- Unread message indicators.
- User blocking and reporting.

Users should not need to reveal personal WhatsApp
numbers simply to communicate inside the app.

# 8. COMMUNITY

Community is a social section available to paid users.

## 8.1 Post Creation

Users can:

- Publish text posts.
- Upload photographs.
- Share information.
- Create buying posts.
- Create selling posts.
- Post items for rent.
- Post accommodation requirements.

## 8.2 Social Interactions

- Like posts.
- Comment on posts.
- Share posts.
- Follow users.
- View community activity.
- Browse community categories.

## 8.3 Marketplace

Support posts involving:

- Buy.
- Sell.
- Rent.
- List items.
- General community announcements.

# 9. PROFILE AND SETTINGS

The profile section should include:

1. User Profile.
2. About Founder.
3. Our Vision.
4. Settings.
5. Payment History.
6. Logout.

## Settings

Include:

- Dark mode.
- Light mode.
- Notification preferences.
- Privacy settings.
- Account management.
- Help and support.
- Language preferences.
- Security options.

# 10. LISTER DASHBOARD

Provide a dedicated dashboard for Listers.

## Dashboard Features

- Add new listing.
- Edit listing.
- Delete listing.
- Upload photographs.
- Upload videos.
- Manage availability.
- View listing views.
- View listing unlock counts.
- Manage enquiries.
- Manage incoming messages.
- Manage property visit requests.
- Track approval status.
- Track verification status.

## Listing Management

Listers should be able to mark a property as:

- Available.
- Occupied.
- Reserved.

Only approved, successfully verified listings can
be publicly published.

# 11. SMART SEARCH AND FILTERS

Provide advanced search functionality.

Filters should include:

- City.
- Locality.
- Minimum budget.
- Maximum budget.
- Rent.
- Security deposit.
- Single room.
- Shared room.
- Entire flat.
- Number of bedrooms.
- Boys.
- Girls.
- Co-living.
- Furnished.
- Semi-furnished.
- Unfurnished.
- Immediate availability.
- College or office proximity.

# 12. SAVED AND FAVOURITE LISTINGS

- Save favourite listings.
- Dedicated saved listings section.
- Remove saved listings.
- View saved properties.
- Notify users if saved listings become unavailable.

# 13. SMART FLATMATE MATCHING

Provide a flatmate discovery and compatibility system.

Matching preferences should include:

- Gender preference.
- Budget.
- Food preference.
- Vegetarian/non-vegetarian.
- Smoking preference.
- Sleep schedule.
- Student or working professional.
- Cleanliness preferences.
- Preferred location.

Display compatible flatmates and allow users
to connect through the chat system.

# 14. VERIFICATION AND TRUST SYSTEM

- WhatsApp verification.
- Profile verification.
- Lister verification.
- Property verification.
- Verified property badge.
- User reporting.
- Suspicious listing reporting.
- User blocking.
- Reviews and ratings.

Property verification must be distinguished from
basic mobile number verification.

# 15. PUSH NOTIFICATIONS

Send notifications for:

- New messages.
- New matching listings.
- Community likes and comments.
- Saved listing availability changes.
- Subscription updates.
- Listing approval or rejection.
- Verification status changes.
- Property visit requests.
- New enquiries.
- Support ticket updates.

# 16. ADDITIONAL LISTING INFORMATION

Allow Listers to provide:

- Security deposit.
- Monthly maintenance.
- Electricity charges.
- Water charges.
- Furnishing information.
- Parking.
- Balcony.
- Attached bathroom.
- Kitchen.
- House rules.
- Move-in date.
- Preferred tenant type.
- Available facilities.

# 17. SUBSCRIPTION WALLET

The wallet must show:

- Remaining listing unlock credits.
- Used unlock credits.
- Previous purchases.
- Payment history.
- Transaction receipts.
- Payment failure status.
- Package information.

# 18. RECENTLY VIEWED LISTINGS

- Display recently opened listings.
- Allow users to revisit listings.
- Show current availability.
- Allow removal from viewing history.

# 19. ADMIN SAFETY AND MODERATION

Provide administrative functionality for:

- Managing users.
- Managing listings.
- Reviewing reported listings.
- Moderating community content.
- Handling complaints.
- Suspending suspicious accounts.
- Managing verification.
- Monitoring employee activity.

# 20. VIRTUAL PROPERTY TOUR

Listers should be able to upload:

- Property videos.
- Room videos.
- 360-degree photographs.
- Additional property photographs.

Viewers should be able to inspect properties before
scheduling an actual visit.

# 21. COMPARE LISTINGS

Allow users to compare 2–3 properties.

Comparison information:

- Rent.
- Security deposit.
- Location.
- Facilities.
- Room count.
- Furnishing.
- Property size, if provided.
- Availability.

# 22. AVAILABILITY CALENDAR

Listers should be able to update availability.

Possible statuses:

- Available.
- Occupied.
- Reserved.

Display availability information to viewers.

# 23. SCHEDULE PROPERTY VISIT

Viewers should be able to:

- Request property visits.
- Select preferred dates.
- Select available time slots.
- Send visit requests.

Listers should be able to:

- Accept requests.
- Reject requests.
- Suggest another time.
- View upcoming visits.

Send notifications when requests are updated.

# 24. LISTING ENQUIRY SYSTEM

Provide structured enquiry options.

Users should be able to enquire about:

- Property availability.
- Security deposit.
- Move-in date.
- Number of occupants.
- Rent.
- Facilities.

# 25. AI PROPERTY RECOMMENDATIONS

Provide personalised accommodation recommendations.

Recommendations may consider:

- Budget.
- Location.
- Search history.
- Saved listings.
- Property preferences.
- Previous user activity.

# 26. RENT AND BUDGET CALCULATOR

Allow users to calculate:

- Total monthly rent.
- Per-person rent.
- Security deposit.
- Maintenance.
- Electricity.
- Water.
- Estimated monthly expenses.

Support shared accommodation calculations.

# 27. FLATMATE COMPATIBILITY SCORE

Provide a compatibility score based on:

- Food preferences.
- Lifestyle.
- Budget.
- Sleeping habits.
- Cleanliness.
- Location.
- Other selected preferences.

The score should be based on disclosed user preferences,
not sensitive personal assumptions.

# 28. SAVED SEARCH ALERTS

Users should be able to save search preferences.

Notify them when new listings match their saved searches.

# 29. VERIFIED PROPERTY BADGE

Display a verified badge only after the required
property verification has been completed successfully.

A badge must not be awarded merely because a listing
has been approved by an employee.

# 30. SAFETY AND EMERGENCY ASSISTANCE

Provide:

- Emergency contact access.
- Report suspicious activity.
- Contact support.
- Report a user.
- Block a user.
- Safety information.

# 31. PREMIUM MEMBERSHIP BENEFITS

Support premium-only functionality.

Potential premium benefits include:

- Google Maps access.
- Advanced filters.
- Priority listings.
- Early access to selected listings.
- Additional discovery features.

The exact benefits must be configurable.

# 32. SHARE LISTINGS

Users should be able to share accommodation listings.

Supported sharing options:

- WhatsApp.
- Instagram.
- Other supported applications.
- Copy listing link.

Shared listing previews should contain:

- Property photograph.
- Listing title.
- Rent.
- Basic description.
- General location.

Important:
Never expose confidential addresses, private contact
details or locked information through shared links.

A person opening a shared link must follow the normal
application access and unlock rules.

# 33. DUPLICATE AND FAKE LISTING DETECTION

Implement listing safety checks.

The system should help identify:

- Duplicate listing photographs.
- Repeated property addresses.
- Suspicious listing activity.
- Potentially fake listings.
- Repeated or misleading listing information.

Flag suspicious listings for employee/admin review.

Users should be able to report fake listings.

The system should not automatically permanently reject
a listing solely because an automated check raises a flag.

# 34. EMPLOYEE LISTING APPROVAL AND VERIFICATION SYSTEM

This is a mandatory core functionality.

Every new listing must pass employee approval and
property verification before becoming publicly visible.

## 34.1 Separate Employee Login

Create a separate employee login interface.

Requirements:

- Separate employee authentication.
- Employee access must not be available to normal users.
- Only authorised employees can review and approve listings.
- Employee permissions must be controlled.
- Employees must have a dedicated dashboard.

## 34.2 Listing Submission

When a Lister submits a listing:

1. Save the submitted listing.
2. Assign Pending Approval status.
3. Do not publish it on the public feed.
4. Make it available in the employee review queue.

## 34.3 Employee Review

Employees should be able to review:

- Listing title.
- Property description.
- Rent.
- Security deposit.
- Address.
- Photographs.
- Videos.
- Property facilities.
- Other submitted information.

Employees must have two primary actions:

- Approve.
- Reject.

## 34.4 Mandatory Rejection Reason

A rejection reason is compulsory.

An employee must not be able to reject a listing
without providing a reason.

Examples:

- Incorrect rent information.
- Missing property photographs.
- Incomplete address.
- Incomplete property details.
- Suspicious photographs.
- Duplicate listing.
- Incorrect information.

The rejection reason must be visible to the Lister.

Send an in-app notification explaining the rejection.

## 34.5 Changes Required and Editing

If a listing requires corrections:

1. Employee selects Changes Required.
2. Employee provides a detailed correction reason.
3. Listing returns to the Lister.
4. Lister can edit the listing.
5. Lister can update photographs and videos.
6. Lister can correct rent and property information.
7. Lister can update the address and description.
8. Lister resubmits the listing.
9. The listing enters employee review again.

All corrected listings must pass the required approval
and verification process.

Unapproved changes must never appear publicly.

## 34.6 Employee Approval

Once the employee approves the listing:

- Update the listing status to Approved.
- Start the property verification process.
- Record the approval timestamp.
- Make the verification status visible to the Lister.

Employee approval does not mean the property is
already verified or publicly published.

## 34.7 48-Hour Verification Requirement

Property verification must be completed within
48 hours after employee approval.

Requirements:

- Record the verification start timestamp.
- Display verification status to the Lister.
- Display the verification deadline.
- Show the remaining verification time.
- Allow authorised employees to update verification status.
- Flag overdue verification cases for attention.

If verification is not completed within 48 hours,
the listing must not automatically become verified.

The case must be escalated for employee/admin attention.

## 34.8 Verification Result

Possible results:

- Verification Pending.
- Verified.
- Verification Failed.

Only successfully verified listings may proceed
to final publication.

## 34.9 Final Publication

A listing becomes publicly visible only after:

1. Lister submission.
2. Employee approval.
3. Successful property verification.
4. Final publication status.

Once published, the listing becomes available
on the main feed according to normal access rules.

## 34.10 Employee Dashboard

Employee dashboard must include:

- Pending listings.
- Approved listings.
- Rejected listings.
- Changes required.
- Verification pending.
- Verified listings.
- Verification failed.
- Overdue verification cases.
- Listing photographs and videos.
- Review history.
- Approval timestamp.
- Verification deadline.
- Rejection reason.
- Employee activity history.

## 34.11 Listing Statuses

The application should support these statuses:

| Status | Meaning |
|---|---|
| Draft | Listing not submitted |
| Pending Approval | Waiting for employee |
| Changes Required | Lister must edit listing |
| Rejected | Listing rejected |
| Approved | Employee approved listing |
| Verification Pending | Verification in progress |
| Verified | Property verification successful |
| Verification Failed | Verification unsuccessful |
| Published | Listing visible publicly |
| Occupied | Property no longer available |
| Reserved | Property reserved |

## 34.12 Review History

Maintain a record of:

- Original submission.
- Employee review.
- Rejection reasons.
- Requested corrections.
- Lister edits and resubmissions.
- Approval history.
- Verification history.
- Final publication.

Each review action should record the employee,
action and timestamp.

# 35. USER INTERFACE AND ANIMATIONS

The entire application should have a consistent,
professional visual identity.

Requirements:

- Modern UI.
- Smooth animations.
- Attractive welcome screen.
- Smooth page transitions.
- Animated loading states.
- Interactive buttons.
- Professional listing cards.
- Consistent typography.
- Clean navigation.
- Responsive layouts.
- Dark mode.
- Light mode.

The final colour palette and branding will be
selected separately by the project owner.

# 36. ADDITIONAL USER EXPERIENCE REQUIREMENTS

- Clear loading indicators.
- Empty states for sections without content.
- Error messages for failed actions.
- Confirmation before destructive actions.
- Clear subscription information.
- Clear access restrictions.
- Consistent notification behaviour.
- Easy navigation between sections.

# 37. APPLICATION NAVIGATION

The main navigation should provide access to:

1. Home / Feed.
2. Maps.
3. Chat.
4. Community.
5. Profile.

Additional screens should be accessible through
appropriate navigation and dashboard controls.

The Lister dashboard and employee portal should
have appropriate separate access.

---

# 38. IMPORTANT BUSINESS RULES WITHIN THE APP

1. WhatsApp verification is mandatory.
2. Full listing addresses remain confidential until
   the listing is successfully unlocked.
3. Public listing feeds must show only approved,
   verified and published listings.
4. Only authorised employees can approve listings.
5. Employee approval and property verification
   are separate processes.
6. Verification must be completed within 48 hours
   after employee approval.
7. Overdue verification must be escalated.
8. Rejection requires a mandatory reason.
9. Listers must be able to correct and resubmit
   listings when changes are requested.
10. Unapproved listing edits must not become public.
11. Paid access controls community functionality.
12. Premium access controls the Google Maps feature.
13. Unlock credits must be tracked accurately.
14. Confidential information must remain protected
    in APIs and shared listing links.
15. Duplicate listing detection should flag suspicious
    content for review.

---

# 39. OPEN QUESTIONS REQUIRING OWNER CONFIRMATION

The following decisions must not be assumed by the developer.

## Subscription Structure

Two pricing structures have been proposed:

Model A:
- ₹300 for 5 listing unlocks.
- ₹500 for 10 listing unlocks.

Model B:
- ₹249 for 3 listing unlocks.
- ₹400 for 5 listing unlocks.

Confirm whether these models belong to different
user categories or represent alternative packages.

## Premium Membership

Confirm whether premium membership is separate
from listing-unlock packages.

## Community Access

Confirm whether any paid subscription provides
community access or only a particular package.

## Employee Verification

Confirm the exact property verification procedure
and what evidence employees must collect.

The 48-hour verification deadline begins after
employee approval.

## User Roles

Confirm whether a single account can switch between
Viewer and Lister roles.

## Listing Unlocks

Confirm whether an unlocked listing remains
accessible permanently or for a limited period.

## Final Design

The application owner will provide the final
colour palette, logo and branding preferences.

---

# 40. FINAL EXPECTATION

FM | FlatMates should deliver a complete,
modern accommodation and flatmate discovery
experience.

The application must provide:

- Easy accommodation discovery.
- Secure listing unlocks.
- Reliable communication.
- Smart flatmate matching.
- Location-based property discovery.
- Community interaction.
- Property verification.
- Employee-controlled listing approval.
- Clear rejection and correction workflows.
- Strong privacy and safety controls.
- Smooth animations and professional UI.

The employee approval and property verification
workflow is a critical requirement and must not
be skipped or replaced by automatic publication.

**END OF REQUIREMENTS DOCUMENT**
