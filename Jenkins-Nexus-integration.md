# Jenkins - Nexus integration

Nexus is used to both host dependencies for Devonfw projects to download (common Maven ones, custom ones such as `ojdb` and even Devonfw so-far-IP modules). Moreover, it will host our projects' build artifacts (`.jar`, `.war`, ...) and expose them for us to download, wget and so on. A team should have a bidirectional relation with its Nexus repository.