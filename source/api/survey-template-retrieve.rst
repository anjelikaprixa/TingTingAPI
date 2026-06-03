:orphan:

Retrieve Survey Template
========================

+-----------------------------------------------------------------------+-------------------+-----------------+
| URL                                                                   | Required Values   | HTTP Methods    |
+=======================================================================+===================+=================+
| https://app.tingting.io/api/v1/survey-templates/<id>/                 | Template ID       |      GET        |
+-----------------------------------------------------------------------+-------------------+-----------------+

Returns a single survey template by ID. Replace ``<id>`` with the template ID.

Sample Request:

.. code-block:: http

    GET /api/v1/survey-templates/3/
    Authorization: Token <token>

Sample Response (200 OK):

.. code-block:: json

    {
      "id": 3,
      "name": "Simple DTMF Survey",
      "voice": {
        "id": 5,
        "voice_display_name": "Rijan",
        "voice_internal_name": "np_rijan",
        "is_premium": false,
        "is_beta": false
      },
      "length_factor": "1.00",
      "content": [
        {
          "order": 0,
          "content_type": "say",
          "response_type": "dtmf",
          "input_name": "rating",
          "audio_file": null
        }
      ],
      "created_at": "2026-06-02T12:00:00Z"
    }

**Error Response (404 Not Found):**

.. code-block:: json

    { "detail": "No SurveyTemplate matches the given query." }
