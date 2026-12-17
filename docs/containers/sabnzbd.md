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
<tr><td><div id="tag30617" onclick="CopyToClipboard('tag30617');return false;" class="tag-decoration">nightly</div><div id="tag9154" onclick="CopyToClipboard('tag9154');return false;" class="tag-decoration">nightly-6605a61</div><div id="tag7801" onclick="CopyToClipboard('tag7801');return false;" class="tag-decoration">nightly-9528f5a4f48fe454eda502b6a138863559fe3ee5</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/6605a610ff6d068863dbd77be37c2793902b8991" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963970975" target="_blank">2026-12-17 03:00:28</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29090" onclick="CopyToClipboard('tag29090');return false;" class="tag-decoration">release</div><div id="tag7380" onclick="CopyToClipboard('tag7380');return false;" class="tag-decoration">release-b5581f3</div><div id="tag10698" onclick="CopyToClipboard('tag10698');return false;" class="tag-decoration">release-5.2.0</div><div id="tag19349" onclick="CopyToClipboard('tag19349');return false;" class="tag-decoration">release-v5</div><div id="tag22506" onclick="CopyToClipboard('tag22506');return false;" class="tag-decoration">release-v5.2</div><div id="tag5816" onclick="CopyToClipboard('tag5816');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/b5581f3e1eef83da1b1089965564dd0b779423a4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49925724779" target="_blank">2026-12-16 22:53:57</a></td></tr>
<tr><td><div id="tag22108" onclick="CopyToClipboard('tag22108');return false;" class="tag-decoration">testing</div><div id="tag32273" onclick="CopyToClipboard('tag32273');return false;" class="tag-decoration">testing-ca813d8</div><div id="tag24503" onclick="CopyToClipboard('tag24503');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag12921" onclick="CopyToClipboard('tag12921');return false;" class="tag-decoration">testing-v5</div><div id="tag27755" onclick="CopyToClipboard('tag27755');return false;" class="tag-decoration">testing-v5.2</div><div id="tag28904" onclick="CopyToClipboard('tag28904');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/ca813d8a4fc3684be637cbed3244a2cb12c5192d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49963970020" target="_blank">2026-12-17 03:00:28</a></td></tr>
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
