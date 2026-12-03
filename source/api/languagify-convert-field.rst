Convert Contact Field
=====================

+----------------------------------------------------------------------------+-------------------+-----------------+
| URL                                                                        | Required Values   | HTTP Methods    |
+============================================================================+===================+=================+
| https://app.tingting.io/api/v1/campaign/<campaign_id>/nepalification/      | selected_fields   |      POST       |
+----------------------------------------------------------------------------+-------------------+-----------------+
| https://app.tingting.io/api/v1/campaign/<campaign_id>/sinhalification/     | selected_fields   |      POST       |
+----------------------------------------------------------------------------+-------------------+-----------------+
| https://app.tingting.io/api/v1/campaign/<campaign_id>/tamilification/      | selected_fields   |      POST       |
+----------------------------------------------------------------------------+-------------------+-----------------+

Converts one contact field of a campaign into the script of the campaign's voice language and
saves the result as a new field on every contact that has a value for it. Replace
``<campaign_id>`` with your campaign ID and use the endpoint that matches the voice language
(see :doc:`languagify`).

The request waits until the conversion is finished. Large contact lists can take a minute or
more, so use a generous client timeout (120 seconds or more).

Header Example:

.. code-block:: text

    Authorization: Bearer <your_access_token>
    Content-Type: application/json

**Request Body:**

``selected_fields`` (string, **required**)
    The contact field to convert: the key used in ``other_variables``, without the
    ``tags_`` prefix (for example ``"name"``, not ``"tags_name"``). One field per request.
    An already converted field (ending in ``__nepalified``, ``__sinhalified`` or
    ``__tamilified``) cannot be converted again.

``voice_input`` (integer, optional)
    A voice ID from :doc:`voice-assistance`. Use it when you are about to change the
    campaign's voice and want to convert for the new voice now. When left out, the voice
    saved on the campaign is used.

Sample Request:

.. code-block:: json

    {
        "selected_fields": "name"
    }

**Sample Response — Nepali (200 OK):**

The Nepali endpoint returns ``true`` when the conversion has run. The converted values are
saved as ``name__nepalified``.

.. code-block:: json

    true

**Sample Response — Sinhala or Tamil (200 OK):**

.. code-block:: json

    {
        "updated": 120,
        "field": "name__sinhalified",
        "language": "si"
    }

- ``updated``: number of contacts that received the converted value.
- ``field``: the new field name. Use it in your message as ``{tags_name__sinhalified}``.
- ``language``: ``si`` for Sinhala, ``ta`` for Tamil.

After the conversion, the new field is part of each contact's ``other_variables``
(see :doc:`contact-list`):

.. code-block:: json

    {
        "number": "0771234567",
        "other_variables": {
            "name": "Nimal Perera",
            "name__sinhalified": "නිමල් පෙරේරා"
        }
    }

**What is converted (Sinhala and Tamil):**

- Names and other words are written phonetically in the target script. They are not
  translated.
- Numbers, amounts, dates, phone numbers, URLs, email addresses, codes such as ``INV-2024``
  and ``{placeholders}`` are kept exactly as they are.
- Values that are only numbers, or are already in the target script, are kept as they are.
- Each value can be up to 500 characters.

**Error Responses (400 Bad Request):**

- ``{"message": "Select a Nepali, Sinhala or Tamil voice first."}``
  The campaign (or ``voice_input``) has no voice, or the voice is not Nepali, Sinhala or Tamil.
- ``{"message": "Conversion must match the selected voice language."}``
  The endpoint does not match the voice language, for example ``tamilification`` on a
  campaign with a Sinhala voice.
- ``{"message": "Select an original contact field to convert."}``
  ``selected_fields`` is missing or empty, or it names an already converted field.
- ``{"message": "Select a valid voice."}``
  ``voice_input`` is not a valid voice ID.
- ``{"message": "The selected field has no text values to convert."}``
  Sinhala/Tamil only: no contact has a text value for this field.
- ``{"message": "Contact values must be at most 500 characters."}``
  Sinhala/Tamil only: a value in the field is too long. Nothing is saved.

**Error Responses (403 Forbidden):**

- ``{"message": "Language conversion access is required."}``
  Languagify is not enabled for your account. Contact the TingTing team.
- ``{"message": "This voice is not available to your account."}``
  The selected voice is a beta voice your account cannot use.

**Error Responses (404 Not Found):**

- ``{"detail": "No CampaingModel matches the given query."}``
  The campaign does not exist or does not belong to you.

**Error Responses (500 / 502):**

- ``500`` ``{"error": "Failed to Nepalify"}``
  Nepali only: no value could be converted. Try again later.
- ``502`` ``{"message": "Could not convert this field right now. Please try again."}``
  Sinhala/Tamil only: the conversion service did not respond. Nothing is saved.
