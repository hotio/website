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
<tr><td><div id="tag7406" onclick="CopyToClipboard('tag7406');return false;" class="tag-decoration">nightly</div><div id="tag20098" onclick="CopyToClipboard('tag20098');return false;" class="tag-decoration">nightly-688e016</div><div id="tag6725" onclick="CopyToClipboard('tag6725');return false;" class="tag-decoration">nightly-4c27e6824dbe57999789eebfdefdbc801be454ac</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/688e016e79face6f35d259d4a6fedd5e2a9a985d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50903020981" target="_blank">2026-12-21 21:26:37</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17580" onclick="CopyToClipboard('tag17580');return false;" class="tag-decoration">release</div><div id="tag3194" onclick="CopyToClipboard('tag3194');return false;" class="tag-decoration">release-4e657cd</div><div id="tag25763" onclick="CopyToClipboard('tag25763');return false;" class="tag-decoration">release-5.2.0</div><div id="tag12598" onclick="CopyToClipboard('tag12598');return false;" class="tag-decoration">release-v5</div><div id="tag31179" onclick="CopyToClipboard('tag31179');return false;" class="tag-decoration">release-v5.2</div><div id="tag24584" onclick="CopyToClipboard('tag24584');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/4e657cd10993ad11a576c815b50adde9faf49ecb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371865984" target="_blank">2026-12-18 19:29:31</a></td></tr>
<tr><td><div id="tag29797" onclick="CopyToClipboard('tag29797');return false;" class="tag-decoration">testing</div><div id="tag27369" onclick="CopyToClipboard('tag27369');return false;" class="tag-decoration">testing-28417cd</div><div id="tag9735" onclick="CopyToClipboard('tag9735');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/28417cd02738a504f8b8180d99b9a7527e323abc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50959083258" target="_blank">2026-12-22 03:00:16</a></td></tr>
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
