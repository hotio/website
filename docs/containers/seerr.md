---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag25385" onclick="CopyToClipboard('tag25385');return false;" class="tag-decoration">nightly</div><div id="tag15194" onclick="CopyToClipboard('tag15194');return false;" class="tag-decoration">nightly-2714285</div><div id="tag11141" onclick="CopyToClipboard('tag11141');return false;" class="tag-decoration">nightly-a60e1da63d94d28c417141ce49eeb25faaaf4b5a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/271428544c3e097c748ce1b9e85f3f75c00e215d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/48345836058" target="_blank">2026-12-09 16:11:22</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25375" onclick="CopyToClipboard('tag25375');return false;" class="tag-decoration">release</div><div id="tag5646" onclick="CopyToClipboard('tag5646');return false;" class="tag-decoration">release-02a8143</div><div id="tag27157" onclick="CopyToClipboard('tag27157');return false;" class="tag-decoration">release-3.5.2</div><div id="tag10250" onclick="CopyToClipboard('tag10250');return false;" class="tag-decoration">release-v3</div><div id="tag2855" onclick="CopyToClipboard('tag2855');return false;" class="tag-decoration">release-v3.5</div><div id="tag12705" onclick="CopyToClipboard('tag12705');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/02a8143fb7ee96040bf6b22b15213cd60196424c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/48345826660" target="_blank">2026-12-09 16:11:19</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
