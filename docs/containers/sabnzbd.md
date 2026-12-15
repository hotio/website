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
<tr><td><div id="tag17910" onclick="CopyToClipboard('tag17910');return false;" class="tag-decoration">nightly</div><div id="tag29677" onclick="CopyToClipboard('tag29677');return false;" class="tag-decoration">nightly-6899498</div><div id="tag6067" onclick="CopyToClipboard('tag6067');return false;" class="tag-decoration">nightly-ca4aa5a9a78eae32f48d31a7a0fa72306c40e1bb</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/68994983e2bf8f8480e37634e2d13cb74f2a131a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487092871" target="_blank">2026-12-15 07:20:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag3628" onclick="CopyToClipboard('tag3628');return false;" class="tag-decoration">release</div><div id="tag1138" onclick="CopyToClipboard('tag1138');return false;" class="tag-decoration">release-20aa7e3</div><div id="tag4298" onclick="CopyToClipboard('tag4298');return false;" class="tag-decoration">release-5.2.0</div><div id="tag4544" onclick="CopyToClipboard('tag4544');return false;" class="tag-decoration">release-v5</div><div id="tag15556" onclick="CopyToClipboard('tag15556');return false;" class="tag-decoration">release-v5.2</div><div id="tag26734" onclick="CopyToClipboard('tag26734');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/20aa7e303da2b918f54a0327856de90e221101cd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487093942" target="_blank">2026-12-15 07:20:24</a></td></tr>
<tr><td><div id="tag7528" onclick="CopyToClipboard('tag7528');return false;" class="tag-decoration">testing</div><div id="tag12485" onclick="CopyToClipboard('tag12485');return false;" class="tag-decoration">testing-b63361c</div><div id="tag22492" onclick="CopyToClipboard('tag22492');return false;" class="tag-decoration">testing-5.2.0RC4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/b63361cf82d5697d72bb38511a28e0984d2ac03b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48893162863" target="_blank">2026-12-11 22:53:55</a></td></tr>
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
