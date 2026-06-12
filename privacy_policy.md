# Privacy Policy for MapifyIt Tracking

**Effective date:** June 12, 2026

MapifyIt Tracking ("the app") is a rider dispatch and delivery application. This Privacy Policy explains what information the app collects, how it is used, when it may be shared, and the choices available to users.

This policy is intended for the mobile application contained in this repository and for its related backend services, including API and real-time socket connections used by the app.

## 1. Information We Collect

The app may collect and process the following categories of information:

### Account and identity information

- Name
- Email address
- Phone number, if provided during account setup or maintained in the rider profile
- Date of birth
- Company code or employer/dispatcher code
- Rider account identifiers issued by the backend

### Verification and onboarding information

- Profile photo, if uploaded
- Identity and verification documents submitted through the app, such as national ID or similar rider verification documents
- Document review or resubmission status returned by the backend

### Location information

- Precise location while the app is in use
- Precise background location while the rider is on duty, online, or when the operating system delivers a background location event needed for dispatch, tracking, or active delivery operations
- Live latitude and longitude updates shared with backend services and real-time dispatch sockets

### Delivery and operational information

- Rider availability and online/offline status
- Order offers, accepted orders, active delivery status, proof-of-delivery configuration, and related dispatch updates
- Navigation-related coordinates such as pickup and dropoff locations

### Device and app information

- Push notification token
- Device and platform details needed for notification registration and compatibility
- App version and runtime state needed to keep sessions active and services functioning

### Information stored locally on the device

The app stores certain information locally on the device to support login, restore app state, and improve continuity. This may include:

- Access tokens and refresh tokens
- User ID and company code
- Cached rider profile and company profile data
- Registration draft data
- Active order state
- Proof-of-delivery configuration cache
- Saved language or app preference settings
- Pending notification or dispatch payload state used to resume app flows

## 2. How We Use Information

We use information collected through the app to:

- Create and manage rider accounts
- Verify company affiliation and company branding
- Authenticate riders and maintain secure sessions
- Send password reset and verification flows
- Enable dispatch, live order offers, and active order updates
- Show the rider's location on the map and provide operational tracking
- Update rider location in the foreground and background when required for delivery operations
- Support proof-of-delivery and order completion workflows
- Send push notifications and local notifications about offers, account review status, dispatch events, cancellations, and permission issues
- Restore app state when the app resumes or is reopened
- Troubleshoot reliability, connectivity, and service issues
- Meet operational, safety, fraud-prevention, and legal obligations

## 3. Location Data

MapifyIt Tracking uses precise location because location is central to the rider dispatch experience.

Location data may be used to:

- Show the rider's current position
- Determine rider availability for nearby dispatch activity
- Send rider location updates to backend services
- Support active deliveries and related route visibility
- Continue tracking while the app is in the background, where permitted by the operating system and granted permissions

On iOS and Android, the app may request foreground and background location permissions. If a rider enables online or active-duty workflows, background location may continue to be transmitted when required for dispatch and delivery operations.

## 4. Notifications

The app uses Firebase Cloud Messaging and local device notifications to:

- Notify riders of new delivery offers
- Notify riders of order cancellations or other dispatch changes
- Notify riders about account approval, rejection, or document resubmission status
- Warn riders when location services, notification permissions, or other required settings are disabled

Push notification tokens may be stored and registered with backend services so notifications can be delivered to the correct device.

## 5. Camera, Photos, and Files

The app may request access to the camera, photo library, or file storage so riders can:

- Upload a profile image
- Upload or re-upload verification documents
- Provide images or files required during registration, verification, or compliance flows

The app does not need access to these features unless the rider chooses an upload flow that requires them.

## 6. How Information Is Shared

Information may be shared:

- With the backend services that power rider authentication, dispatch, orders, company theming, notifications, and profile management
- With the rider's company, employer, dispatcher, or platform operator as needed to manage rider onboarding, verification, availability, and deliveries
- With service providers that support app functionality, such as Firebase Cloud Messaging for push notifications
- When required by law, regulation, court order, or other valid legal process
- To protect the safety, rights, property, users, platform integrity, or the public

The app in this repository does not include third-party advertising SDKs.

## 7. Data Retention

Data is retained for as long as necessary to:

- Provide app functionality
- Maintain rider accounts and operational records
- Comply with legal, regulatory, tax, accounting, fraud-prevention, or dispute-resolution requirements

Some information is also stored locally on the rider's device until it is removed by logout, app reset, reinstallation, or app data clearing.

## 8. Security

We use reasonable technical and organizational measures to protect information processed through the app. These may include authenticated API access, token-based sessions, controlled backend access, and operating-system-level permission controls.

However, no method of transmission over the internet or electronic storage is completely secure, and absolute security cannot be guaranteed.

## 9. User Choices

Depending on applicable law and the operational requirements of the platform, riders may be able to:

- Access and update profile information
- Change certain app permissions through device settings
- Log out and clear active app sessions from the device
- Request correction or deletion of certain personal information, subject to operational and legal requirements

Please note that disabling location, notifications, or related permissions may limit or prevent important dispatch and delivery functionality.

## 10. Children's Privacy

This app is not intended for children. Riders must meet the applicable age and eligibility requirements imposed by the platform or local law. The app is not intended for use by anyone under 16 years of age.

## 11. International Data Transfers

If the app, backend, company operator, or service providers operate in more than one country, information may be processed or stored outside the rider's country of residence, subject to applicable law.

## 12. Changes to This Privacy Policy

This Privacy Policy may be updated from time to time. The updated version will be posted at the location where this policy is published, and the effective date will be revised when changes are made.

## 13. Contact

For privacy questions, access or deletion requests, or complaints, contact:

- hi@mapifyit.com
