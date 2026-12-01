---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag30033" onclick="CopyToClipboard('tag30033');return false;" class="tag-decoration">nightly</div><div id="tag1437" onclick="CopyToClipboard('tag1437');return false;" class="tag-decoration">nightly-b0c8077</div><div id="tag20563" onclick="CopyToClipboard('tag20563');return false;" class="tag-decoration">nightly-1c430490311f54c897e0f433c608a9699a015387</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/b0c8077746a58a416cd78837f18da0ae324de969" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46717327784" target="_blank">2026-12-01 18:39:33</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29740" onclick="CopyToClipboard('tag29740');return false;" class="tag-decoration">release</div><div id="tag31898" onclick="CopyToClipboard('tag31898');return false;" class="tag-decoration">release-45df678</div><div id="tag12478" onclick="CopyToClipboard('tag12478');return false;" class="tag-decoration">release-5.1.3</div><div id="tag4885" onclick="CopyToClipboard('tag4885');return false;" class="tag-decoration">release-v5</div><div id="tag20984" onclick="CopyToClipboard('tag20984');return false;" class="tag-decoration">release-v5.1</div><div id="tag28909" onclick="CopyToClipboard('tag28909');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/45df67830a8a3e2d157796d85b7f07b44771ded8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46107911678" target="_blank">2026-11-28 04:31:02</a></td></tr>
<tr><td><div id="tag18167" onclick="CopyToClipboard('tag18167');return false;" class="tag-decoration">testing</div><div id="tag14085" onclick="CopyToClipboard('tag14085');return false;" class="tag-decoration">testing-5777db8</div><div id="tag29553" onclick="CopyToClipboard('tag29553');return false;" class="tag-decoration">testing-5.2.0RC3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5777db8241f2c1db485994eefc85cdf298c53e9e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46717342102" target="_blank">2026-12-01 18:39:39</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
