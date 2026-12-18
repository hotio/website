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
<tr><td><div id="tag30898" onclick="CopyToClipboard('tag30898');return false;" class="tag-decoration">nightly</div><div id="tag16566" onclick="CopyToClipboard('tag16566');return false;" class="tag-decoration">nightly-d6b4f68</div><div id="tag10540" onclick="CopyToClipboard('tag10540');return false;" class="tag-decoration">nightly-79a08d6c10ba62bc39be17ddd993ed72ba1255d7</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/d6b4f68f036e64ebdd81674869a334f112c31703" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50034864656" target="_blank">2026-12-17 10:46:19</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag15551" onclick="CopyToClipboard('tag15551');return false;" class="tag-decoration">release</div><div id="tag21229" onclick="CopyToClipboard('tag21229');return false;" class="tag-decoration">release-2a7f14e</div><div id="tag17122" onclick="CopyToClipboard('tag17122');return false;" class="tag-decoration">release-5.2.0</div><div id="tag23639" onclick="CopyToClipboard('tag23639');return false;" class="tag-decoration">release-v5</div><div id="tag8438" onclick="CopyToClipboard('tag8438');return false;" class="tag-decoration">release-v5.2</div><div id="tag21213" onclick="CopyToClipboard('tag21213');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/2a7f14eb9b232064c21334466552927a7282381d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963975702" target="_blank">2026-12-17 03:00:30</a></td></tr>
<tr><td><div id="tag3800" onclick="CopyToClipboard('tag3800');return false;" class="tag-decoration">testing</div><div id="tag25540" onclick="CopyToClipboard('tag25540');return false;" class="tag-decoration">testing-93e6487</div><div id="tag788" onclick="CopyToClipboard('tag788');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag1028" onclick="CopyToClipboard('tag1028');return false;" class="tag-decoration">testing-v5</div><div id="tag14290" onclick="CopyToClipboard('tag14290');return false;" class="tag-decoration">testing-v5.2</div><div id="tag28702" onclick="CopyToClipboard('tag28702');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/93e64876bfbb99042604e692fbeee930d688461c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50199187784" target="_blank">2026-12-18 01:12:42</a></td></tr>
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
