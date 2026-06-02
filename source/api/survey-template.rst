Survey Templates
================

Overview
--------

Survey Templates are reusable, predefined sets of survey steps that can be applied to SURVEY-type campaigns.
Each template stores a voice, a length factor, and an ordered list of steps with optional audio files.

**Base path:** ``/api/v1/survey-templates/``

**Permissions required:**

- User must be a company user (``IsCompanyUser``)
- User must have survey access (``HasSurveyAccess``)
- Write operations are blocked when user is impersonated by a business (``BlockWriteWhenImpersonatedByBusiness``)

.. toctree::
    :maxdepth: 1

    survey-template-list
    survey-template-create
    survey-template-retrieve
    survey-template-update
    survey-template-delete
    survey-template-apply
