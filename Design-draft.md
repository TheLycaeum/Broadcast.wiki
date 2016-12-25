  - Layer 0 : Sites
    Responsibility is to hide details of which site we're sending
    messages to and to provide the upper layer with a consistent API
    for all sites.
    - class Site
      - __init__():
        - Load credentials for this Site
      - send_message(message)
        - Input is a string message
        - Will return a status message if the message could be sent
        - Will raise SiteError if there was any problem while sending.
      - .name 
        - An attribute that gives the name of this Site (e.g. twitter,
          facebook etc.)

    - load_sites() 
        - No inputs
        - Returns a dictionary like so. Each element is an object of
          type Site and is initialised.
             {'TwitterSite, FacebookSite.... ]

    - Exceptions
     - SiteError - Will be raised if a message couldn't be sent.

  - Layer 2 : Social Media Control

     - get_available_sites() -  
       Input : Nothing
       Output : List of 'Site's which you can send messages to

     - send_message(i, message) -
       Input : A 'Site' object and a message to be sent.
       Output : None
       Exceptions : CouldntSendException (raised if there was an error
       while sending)

  - Layer 3 : User interface
    - read_input_from_user(message):
    Input : String to be displayed for the user
    Returns : String entered by user
