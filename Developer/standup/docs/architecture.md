# Initial Architecture

## Mobile Client

Expo, React Native, TypeScript, and Expo Router.

## Application Backend

AWS Amplify Gen 2 will initially provide authentication, API access, data models, and cloud environments.

## Video Pipeline

Video uploading, transcoding, storage, and delivery will be designed separately. The likely architecture is object storage, asynchronous transcoding, CDN delivery, and database records containing video metadata.

## Primary Entities

- User
- CreatorProfile
- Cause
- Video
- RSVP
- Update
- Report

## Important Constraints

- Videos must not be publicly accessible through unrestricted storage URLs.
- Users need clear control over recommendations.
- RSVP information should be private by default.
- Reporting, moderation, blocking, and organizer verification are core infrastructure—not optional polish.
