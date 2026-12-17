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
<tr><td><div id="tag399" onclick="CopyToClipboard('tag399');return false;" class="tag-decoration">nightly</div><div id="tag17314" onclick="CopyToClipboard('tag17314');return false;" class="tag-decoration">nightly-808d383</div><div id="tag22136" onclick="CopyToClipboard('tag22136');return false;" class="tag-decoration">nightly-3.2.1.5860</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/808d383bff7db336f9e2303d554c0a28b6f28556" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49955243331" target="_blank">2026-12-17 01:58:21</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18776" onclick="CopyToClipboard('tag18776');return false;" class="tag-decoration">release</div><div id="tag32444" onclick="CopyToClipboard('tag32444');return false;" class="tag-decoration">release-2320af8</div><div id="tag24398" onclick="CopyToClipboard('tag24398');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/2320af8ad244fe8cfcdd6a1d608de3c7a13d1e07" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49955244395" target="_blank">2026-12-17 01:58:22</a></td></tr>
<tr><td><div id="tag20125" onclick="CopyToClipboard('tag20125');return false;" class="tag-decoration">testing</div><div id="tag26684" onclick="CopyToClipboard('tag26684');return false;" class="tag-decoration">testing-93bb718</div><div id="tag20125" onclick="CopyToClipboard('tag20125');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/93bb71887118505dba53cb4366519d2a61c96767" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49955243554" target="_blank">2026-12-17 01:58:21</a></td></tr>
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
