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
<tr><td><div id="tag32447" onclick="CopyToClipboard('tag32447');return false;" class="tag-decoration">nightly</div><div id="tag13553" onclick="CopyToClipboard('tag13553');return false;" class="tag-decoration">nightly-6605a61</div><div id="tag9690" onclick="CopyToClipboard('tag9690');return false;" class="tag-decoration">nightly-9528f5a4f48fe454eda502b6a138863559fe3ee5</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/6605a610ff6d068863dbd77be37c2793902b8991" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963970975" target="_blank">2026-12-17 03:00:28</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27261" onclick="CopyToClipboard('tag27261');return false;" class="tag-decoration">release</div><div id="tag22956" onclick="CopyToClipboard('tag22956');return false;" class="tag-decoration">release-2a7f14e</div><div id="tag12330" onclick="CopyToClipboard('tag12330');return false;" class="tag-decoration">release-5.2.0</div><div id="tag6118" onclick="CopyToClipboard('tag6118');return false;" class="tag-decoration">release-v5</div><div id="tag32045" onclick="CopyToClipboard('tag32045');return false;" class="tag-decoration">release-v5.2</div><div id="tag8433" onclick="CopyToClipboard('tag8433');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/2a7f14eb9b232064c21334466552927a7282381d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963975702" target="_blank">2026-12-17 03:00:30</a></td></tr>
<tr><td><div id="tag17473" onclick="CopyToClipboard('tag17473');return false;" class="tag-decoration">testing</div><div id="tag23067" onclick="CopyToClipboard('tag23067');return false;" class="tag-decoration">testing-ca813d8</div><div id="tag11607" onclick="CopyToClipboard('tag11607');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag7189" onclick="CopyToClipboard('tag7189');return false;" class="tag-decoration">testing-v5</div><div id="tag12360" onclick="CopyToClipboard('tag12360');return false;" class="tag-decoration">testing-v5.2</div><div id="tag20356" onclick="CopyToClipboard('tag20356');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/ca813d8a4fc3684be637cbed3244a2cb12c5192d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963970020" target="_blank">2026-12-17 03:00:28</a></td></tr>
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
