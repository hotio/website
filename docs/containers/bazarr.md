---
hide:
  - toc
title: hotio/bazarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/bazarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/bazarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/morpheus65535/bazarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag16475" onclick="CopyToClipboard('tag16475');return false;" class="tag-decoration">nightly</div><div id="tag19019" onclick="CopyToClipboard('tag19019');return false;" class="tag-decoration">nightly-5be996e</div><div id="tag1793" onclick="CopyToClipboard('tag1793');return false;" class="tag-decoration">nightly-1.6.4-beta.8</div><div id="tag15673" onclick="CopyToClipboard('tag15673');return false;" class="tag-decoration">nightly-v1</div><div id="tag12148" onclick="CopyToClipboard('tag12148');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag8862" onclick="CopyToClipboard('tag8862');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/5be996e353496f6061b8619108d50efffa4b4ea7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/51041741026" target="_blank">2026-12-22 11:07:01</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13448" onclick="CopyToClipboard('tag13448');return false;" class="tag-decoration">release</div><div id="tag9009" onclick="CopyToClipboard('tag9009');return false;" class="tag-decoration">release-beded58</div><div id="tag13181" onclick="CopyToClipboard('tag13181');return false;" class="tag-decoration">release-1.6.3</div><div id="tag20305" onclick="CopyToClipboard('tag20305');return false;" class="tag-decoration">release-v1</div><div id="tag21318" onclick="CopyToClipboard('tag21318');return false;" class="tag-decoration">release-v1.6</div><div id="tag17038" onclick="CopyToClipboard('tag17038');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/beded580f71906a98c6dea93c24e6c86a9e5149e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/50959956639" target="_blank">2026-12-22 03:05:51</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="bazarr" \
        -p 6767:6767 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6767/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/bazarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      bazarr:
        container_name: bazarr
        image: ghcr.io/hotio/bazarr
        ports:
          - "6767:6767"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6767/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
