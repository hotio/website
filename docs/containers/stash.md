---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag24328" onclick="CopyToClipboard('tag24328');return false;" class="tag-decoration">nightly</div><div id="tag24708" onclick="CopyToClipboard('tag24708');return false;" class="tag-decoration">nightly-ec052b2</div><div id="tag27929" onclick="CopyToClipboard('tag27929');return false;" class="tag-decoration">nightly-1f8b89651abfbba38cd8ac304a551640887a1286</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/ec052b205adc8313e57a5412538752aec35863cc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50033901968" target="_blank">2026-12-17 10:40:52</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21557" onclick="CopyToClipboard('tag21557');return false;" class="tag-decoration">release</div><div id="tag8738" onclick="CopyToClipboard('tag8738');return false;" class="tag-decoration">release-4494681</div><div id="tag32111" onclick="CopyToClipboard('tag32111');return false;" class="tag-decoration">release-0.32.1</div><div id="tag1000" onclick="CopyToClipboard('tag1000');return false;" class="tag-decoration">release-v0</div><div id="tag5423" onclick="CopyToClipboard('tag5423');return false;" class="tag-decoration">release-v0.32</div><div id="tag21423" onclick="CopyToClipboard('tag21423');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/44946813b25c5e71f0d8533af784f84bd258822e" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50236444428" target="_blank">2026-12-18 05:59:58</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
