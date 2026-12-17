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
<tr><td><div id="tag762" onclick="CopyToClipboard('tag762');return false;" class="tag-decoration">nightly</div><div id="tag14607" onclick="CopyToClipboard('tag14607');return false;" class="tag-decoration">nightly-f18abea</div><div id="tag27533" onclick="CopyToClipboard('tag27533');return false;" class="tag-decoration">nightly-1.6.4-beta.2</div><div id="tag8538" onclick="CopyToClipboard('tag8538');return false;" class="tag-decoration">nightly-v1</div><div id="tag1868" onclick="CopyToClipboard('tag1868');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag5938" onclick="CopyToClipboard('tag5938');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/f18abead12ba76972c1e2e00788a9e3a81090fca" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49944482857" target="_blank">2026-12-17 00:46:24</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28629" onclick="CopyToClipboard('tag28629');return false;" class="tag-decoration">release</div><div id="tag9121" onclick="CopyToClipboard('tag9121');return false;" class="tag-decoration">release-6d14c3c</div><div id="tag6284" onclick="CopyToClipboard('tag6284');return false;" class="tag-decoration">release-1.6.3</div><div id="tag31316" onclick="CopyToClipboard('tag31316');return false;" class="tag-decoration">release-v1</div><div id="tag18941" onclick="CopyToClipboard('tag18941');return false;" class="tag-decoration">release-v1.6</div><div id="tag28057" onclick="CopyToClipboard('tag28057');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/6d14c3c337f43385c5d8d551fbdabcc94c5008e2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/49875170483" target="_blank">2026-12-16 18:42:39</a></td></tr>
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
