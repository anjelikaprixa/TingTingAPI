Languagify
==========

Languagify converts the values of a contact field (for example customer names) into the
script of your campaign's voice language, so the voice reads them naturally. Inside the app
the feature is named after the language: **Nepalify** for Nepali, **Sinhalify** for Sinhala
and **Tamilify** for Tamil.

The converted values are saved as a **new contact field** next to the original one. The
original values are never changed, so you can keep using them too.

Example: a contact has ``"name": "Ram Sharma"``. After Nepalify, the same contact also has
``"name__nepalified": "राम शर्मा"``, and your message can use ``{tags_name__nepalified}``.

Before you start
----------------

- **Languagify must be enabled for your account.** It is turned on by the TingTing team.
  Without it, the conversion endpoint returns ``403`` with
  ``"Language conversion access is required."``
- **The campaign needs a Nepali, Sinhala or Tamil voice.** The conversion language always
  follows the voice. See :doc:`voice-assistance` for the voice list.
- **The campaign needs contacts with the field you want to convert**, added through
  ``other_variables`` (see :doc:`add-campaign`).

Supported languages
-------------------

Each language has its own endpoint:
``https://app.tingting.io/api/v1/campaign/<campaign_id>/<endpoint>/``

.. list-table::
    :header-rows: 1
    :widths: 14 16 20 24 26

    * - Language
      - Name in app
      - Voice name starts with
      - ``<endpoint>``
      - Converted field
    * - Nepali
      - Nepalify
      - ``np_``
      - ``nepalification``
      - ``<field>__nepalified``
    * - Sinhala
      - Sinhalify
      - ``si_``
      - ``sinhalification``
      - ``<field>__sinhalified``
    * - Tamil
      - Tamilify
      - ``ta_``
      - ``tamilification``
      - ``<field>__tamilified``

"Voice name" is the voice's ``voice_internal_name`` from :doc:`voice-assistance`.

How to use it
-------------

1. Create the campaign and set a Nepali, Sinhala or Tamil voice (:doc:`add-campaign`).
2. Add contacts with the field to convert in ``other_variables``, for example
   ``{"number": "9841234567", "other_variables": {"name": "Ram Sharma"}}``.
3. Call the conversion endpoint for that language with ``"selected_fields": "name"``
   (:doc:`languagify-convert-field`).
4. Put the converted field in your message as ``{tags_<field>__<suffix>}``, for example:

   .. code-block:: text

       नमस्ते {tags_name__nepalified}, तपाईंको भुक्तानी बाँकी छ।

5. Run the campaign as usual (:doc:`run-campaign`). Each contact hears their own converted value.

.. note::

    Contacts added **after** a conversion do not have the converted field yet. Run the
    conversion again after adding contacts; it fills in the new ones and overwrites the
    earlier converted values.

.. toctree::
    :maxdepth: 1

    languagify-convert-field
