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
<tr><td><div id="tag3503" onclick="CopyToClipboard('tag3503');return false;" class="tag-decoration">nightly</div><div id="tag6371" onclick="CopyToClipboard('tag6371');return false;" class="tag-decoration">nightly-d70f1e3</div><div id="tag9639" onclick="CopyToClipboard('tag9639');return false;" class="tag-decoration">nightly-1.6.4-beta.15</div><div id="tag7944" onclick="CopyToClipboard('tag7944');return false;" class="tag-decoration">nightly-v1</div><div id="tag14805" onclick="CopyToClipboard('tag14805');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag24013" onclick="CopyToClipboard('tag24013');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/d70f1e3f7c2f05dd7bbded0e49c1d8233588fd4d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/52847578376" target="_blank">2026-12-30 21:53:18</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag5624" onclick="CopyToClipboard('tag5624');return false;" class="tag-decoration">release</div><div id="tag28793" onclick="CopyToClipboard('tag28793');return false;" class="tag-decoration">release-6e9b60f</div><div id="tag27648" onclick="CopyToClipboard('tag27648');return false;" class="tag-decoration">release-1.6.3</div><div id="tag14310" onclick="CopyToClipboard('tag14310');return false;" class="tag-decoration">release-v1</div><div id="tag11126" onclick="CopyToClipboard('tag11126');return false;" class="tag-decoration">release-v1.6</div><div id="tag27041" onclick="CopyToClipboard('tag27041');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/6e9b60f13bb51600c9fa896457c61bc6016ad2a3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/52705175374" target="_blank">2026-12-30 07:42:09</a></td></tr>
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
