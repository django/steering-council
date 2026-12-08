---
date: 2026-12-07
members:
  - Carlton Gibson
  - Frank Wiles
  - Lily Foote
  - Tim Schilling
other_attendees:
  - Catherine Holmes
  - Jacob Walls
  - Sarah Boyce
  - Tom Carrick
---

## Agenda

- Action item updates
- Fellows:
    - Discussions needing SC participation
- LLM thread on forum
- New feature flow

## Action items

- Sovereign Tech Agency
    - Tim: Follow up in Jan if we haven’t heard anything
- Tim: Teams Charters
    - Translations: Need to start Transifex forum thread
- New Features improvements
    - Revisit the language around closing, so we can close things
    - Create a curated view of issues for people to participate in a high-impact area
    - Create new project board views with documentation/blog post with how to participate in new feature process
- Frank: Address comments on Vector field DEP
- Frank: Begin working on a draft of what the Steering Council has done this year.
- Circle back on sqlparse library

## Fellows

### Discussions needing SC participation

- “Should literal db_default values skip model validation?” (No.)
    - [https://forum.djangoproject.com/t/should-literal-db-default-values-skip-model-validation/45322](https://forum.djangoproject.com/t/should-literal-db-default-values-skip-model-validation/45322)
    - Jacob is looking for Steering Council feedback. Carlton gave feedback on the post, some others discussed in the meeting.
    - Perhaps do it at the model level.
    - There is a concern of reducing the number of system checks for efficiency.
    - Lily is putting thoughts on the forum post.
- GeoDjango security posture update: [https://forum.djangoproject.com/t/qualifying-the-security-posture-of-spatial-libraries-gdal-geos-proj/46357/8](https://forum.djangoproject.com/t/qualifying-the-security-posture-of-spatial-libraries-gdal-geos-proj/46357/8)
    - Carlton has comments, seeking additional comments from the Steering Council.
    - The threat model is mismatched. The situation could be improved with more documentation around what GeoDjango is expected to be used for, and that other potential use cases could be less secure.
    - We’ll want to document this, potentially with a blog post to communicate the state of things. We don’t have many GeoDjango users who are communicating with us on this, but would like to find some.
    - Jacob: We could add/update the table to have versions and known security issues.
    - Sarah: GeoDjango will need its own security page to communicate that this library has its own security policy that will be different from the rest of Django.
- Post-mortem on Django security issue
    - Sarah and Jacob contemplated a longer form response for recent security issue
        - The first fix from August is more serious
    - Lily: more transparency is better, potentially would cause more unhelpful noise
    - Catherine: It’s worth being careful about the tone of this post so people don’t have the wrong takeaway
