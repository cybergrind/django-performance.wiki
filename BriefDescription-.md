#summary Brief description

Sorry my bad english =)

# Setup

Add to middlewares in settings.py
If you put project into utils, this'll be like that:

    MIDDLEWARE_CLASSES = (
      'django.middleware.common.CommonMiddleware',
      'django.contrib.sessions.middleware.SessionMiddleware',
      'django.middleware.csrf.CsrfViewMiddleware',
      'django.contrib.auth.middleware.AuthenticationMiddleware',
      'django.contrib.messages.middleware.MessageMiddleware',

      'utils.middleware.ProfileMiddleware',
      'utils.middleware.MemoryProfileMiddleware',
    )

# Usage
Any page with GET parameter prof will return execution profiling info.

`http://example.com/example.html?prof=1`

Any page with GET parameter mem_prof will return guppy heap info

`http://example.com/example.html?mem_prof=1`

# Read more
[[Using Guppy Monitor]]

[[Using Kcachegrind]]