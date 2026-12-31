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
<tr><td><div id="tag20233" onclick="CopyToClipboard('tag20233');return false;" class="tag-decoration">nightly</div><div id="tag31967" onclick="CopyToClipboard('tag31967');return false;" class="tag-decoration">nightly-8017920</div><div id="tag1877" onclick="CopyToClipboard('tag1877');return false;" class="tag-decoration">nightly-40978f217a84f737371198872584a7684f69d327</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/80179208f450c7dfb1b78b34372694601de00e89" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/52874593287" target="_blank">2026-12-31 00:56:43</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12893" onclick="CopyToClipboard('tag12893');return false;" class="tag-decoration">release</div><div id="tag22712" onclick="CopyToClipboard('tag22712');return false;" class="tag-decoration">release-250a2a3</div><div id="tag12458" onclick="CopyToClipboard('tag12458');return false;" class="tag-decoration">release-3.5.2</div><div id="tag12409" onclick="CopyToClipboard('tag12409');return false;" class="tag-decoration">release-v3</div><div id="tag1880" onclick="CopyToClipboard('tag1880');return false;" class="tag-decoration">release-v3.5</div><div id="tag4664" onclick="CopyToClipboard('tag4664');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/250a2a3dcc085a03ec288dc82c2dca1858385edc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/52874610092" target="_blank">2026-12-31 00:56:51</a></td></tr>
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
