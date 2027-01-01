Quickstart
==========

See `examples/quickstart.py <https://github.com/ywatanabe1989/scitex-str/blob/develop/examples/quickstart.py>`_ for a runnable example.

.. literalinclude:: ../../examples/quickstart.py
   :language: python

Mask API keys
-------------

Keys shorter than 16 characters are fully masked. For longer keys,
at most one quarter of the characters are visible.

.. code-block:: python

   from scitex_str import mask_api

   mask_api("abc123")                             # "****"
   mask_api("abcdefghijklmnopqrstuvwxyz012345")  # "abcd****2345"
