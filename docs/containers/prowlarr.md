---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag1261" onclick="CopyToClipboard('tag1261');return false;" class="tag-decoration">nightly</div><div id="tag15376" onclick="CopyToClipboard('tag15376');return false;" class="tag-decoration">nightly-f135008</div><div id="tag4613" onclick="CopyToClipboard('tag4613');return false;" class="tag-decoration">nightly-3.2.1.5852</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/f13500885c0b6ee83defbd241150bdb78a96f850" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48425182368" target="_blank">2026-12-09 22:54:48</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2530" onclick="CopyToClipboard('tag2530');return false;" class="tag-decoration">release</div><div id="tag2944" onclick="CopyToClipboard('tag2944');return false;" class="tag-decoration">release-ada219d</div><div id="tag1692" onclick="CopyToClipboard('tag1692');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/ada219d5445899e0232f176bb495c66696d9df24" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48425179814" target="_blank">2026-12-09 22:54:46</a></td></tr>
<tr><td><div id="tag24439" onclick="CopyToClipboard('tag24439');return false;" class="tag-decoration">testing</div><div id="tag983" onclick="CopyToClipboard('tag983');return false;" class="tag-decoration">testing-f8af2d1</div><div id="tag19056" onclick="CopyToClipboard('tag19056');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/f8af2d1117876774b69483d34155513d5650eae5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48425192089" target="_blank">2026-12-09 22:54:49</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
