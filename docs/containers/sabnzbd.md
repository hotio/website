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
<tr><td><div id="tag15207" onclick="CopyToClipboard('tag15207');return false;" class="tag-decoration">nightly</div><div id="tag21823" onclick="CopyToClipboard('tag21823');return false;" class="tag-decoration">nightly-6899498</div><div id="tag6360" onclick="CopyToClipboard('tag6360');return false;" class="tag-decoration">nightly-ca4aa5a9a78eae32f48d31a7a0fa72306c40e1bb</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/68994983e2bf8f8480e37634e2d13cb74f2a131a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487092871" target="_blank">2026-12-15 07:20:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32678" onclick="CopyToClipboard('tag32678');return false;" class="tag-decoration">release</div><div id="tag13993" onclick="CopyToClipboard('tag13993');return false;" class="tag-decoration">release-20aa7e3</div><div id="tag21075" onclick="CopyToClipboard('tag21075');return false;" class="tag-decoration">release-5.2.0</div><div id="tag6477" onclick="CopyToClipboard('tag6477');return false;" class="tag-decoration">release-v5</div><div id="tag29000" onclick="CopyToClipboard('tag29000');return false;" class="tag-decoration">release-v5.2</div><div id="tag19087" onclick="CopyToClipboard('tag19087');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/20aa7e303da2b918f54a0327856de90e221101cd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487093942" target="_blank">2026-12-15 07:20:24</a></td></tr>
<tr><td><div id="tag5358" onclick="CopyToClipboard('tag5358');return false;" class="tag-decoration">testing</div><div id="tag3896" onclick="CopyToClipboard('tag3896');return false;" class="tag-decoration">testing-815a851</div><div id="tag325" onclick="CopyToClipboard('tag325');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag9402" onclick="CopyToClipboard('tag9402');return false;" class="tag-decoration">testing-v5</div><div id="tag18" onclick="CopyToClipboard('tag18');return false;" class="tag-decoration">testing-v5.2</div><div id="tag3865" onclick="CopyToClipboard('tag3865');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/815a851b3f524470473d0351125a5cceb7d2705f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487092765" target="_blank">2026-12-15 07:20:23</a></td></tr>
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
