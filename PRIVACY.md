# Error Pages on TOS privacy policy

The NAS administrator operates the HTTP service and manages its network, reverse proxy and Docker logs.

## Processing and storage

Error Pages uses request paths and headers to choose and render an error response. By default, configured request ID and trace headers can be copied into the response. Operational logs may contain request or connection details. The app uses no application data volume.

## Sharing and external services

Responses go to the client or reverse proxy making the request. The bundled Ghost theme serves its assets locally. Other templates and reverse proxies can have their own external resources and data handling. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub to acquire the package and container image.

## Retention and data requests

The administrator manages access, log retention and deletion. Configure the reverse proxy to forward only the request information needed for error rendering, and leave out private paths, headers and logs when reporting packaging issues.
