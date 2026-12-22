---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19978" onclick="CopyToClipboard('tag19978');return false;" class="tag-decoration">release</div><div id="tag26619" onclick="CopyToClipboard('tag26619');return false;" class="tag-decoration">release-043e461</div><div id="tag13366" onclick="CopyToClipboard('tag13366');return false;" class="tag-decoration">release-2.19.2</div><div id="tag20608" onclick="CopyToClipboard('tag20608');return false;" class="tag-decoration">release-v2</div><div id="tag2016" onclick="CopyToClipboard('tag2016');return false;" class="tag-decoration">release-v2.19</div><div id="tag4958" onclick="CopyToClipboard('tag4958');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/043e461f9e75e260d61e40411e131b0f4674b27b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50378923521" target="_blank">2026-12-18 20:10:49</a></td></tr>
<tr><td><div id="tag28251" onclick="CopyToClipboard('tag28251');return false;" class="tag-decoration">testing</div><div id="tag29130" onclick="CopyToClipboard('tag29130');return false;" class="tag-decoration">testing-1bde064</div><div id="tag31107" onclick="CopyToClipboard('tag31107');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag24377" onclick="CopyToClipboard('tag24377');return false;" class="tag-decoration">testing-v2</div><div id="tag28043" onclick="CopyToClipboard('tag28043');return false;" class="tag-decoration">testing-v2.19</div><div id="tag14824" onclick="CopyToClipboard('tag14824');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/1bde064162f71558740d0f73230600ed4db8b0d7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50972643643" target="_blank">2026-12-22 04:30:47</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
