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
<tr><td><div id="tag11157" onclick="CopyToClipboard('tag11157');return false;" class="tag-decoration">nightly</div><div id="tag14410" onclick="CopyToClipboard('tag14410');return false;" class="tag-decoration">nightly-d6b4f68</div><div id="tag35" onclick="CopyToClipboard('tag35');return false;" class="tag-decoration">nightly-79a08d6c10ba62bc39be17ddd993ed72ba1255d7</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/d6b4f68f036e64ebdd81674869a334f112c31703" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50034864656" target="_blank">2026-12-17 10:46:19</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12186" onclick="CopyToClipboard('tag12186');return false;" class="tag-decoration">release</div><div id="tag29214" onclick="CopyToClipboard('tag29214');return false;" class="tag-decoration">release-2a7f14e</div><div id="tag7882" onclick="CopyToClipboard('tag7882');return false;" class="tag-decoration">release-5.2.0</div><div id="tag27461" onclick="CopyToClipboard('tag27461');return false;" class="tag-decoration">release-v5</div><div id="tag22054" onclick="CopyToClipboard('tag22054');return false;" class="tag-decoration">release-v5.2</div><div id="tag31437" onclick="CopyToClipboard('tag31437');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/2a7f14eb9b232064c21334466552927a7282381d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963975702" target="_blank">2026-12-17 03:00:30</a></td></tr>
<tr><td><div id="tag5629" onclick="CopyToClipboard('tag5629');return false;" class="tag-decoration">testing</div><div id="tag24904" onclick="CopyToClipboard('tag24904');return false;" class="tag-decoration">testing-ca813d8</div><div id="tag5585" onclick="CopyToClipboard('tag5585');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag32449" onclick="CopyToClipboard('tag32449');return false;" class="tag-decoration">testing-v5</div><div id="tag25726" onclick="CopyToClipboard('tag25726');return false;" class="tag-decoration">testing-v5.2</div><div id="tag10473" onclick="CopyToClipboard('tag10473');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/ca813d8a4fc3684be637cbed3244a2cb12c5192d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963970020" target="_blank">2026-12-17 03:00:28</a></td></tr>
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
