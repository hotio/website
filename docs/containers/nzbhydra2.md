---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27682" onclick="CopyToClipboard('tag27682');return false;" class="tag-decoration">release</div><div id="tag19084" onclick="CopyToClipboard('tag19084');return false;" class="tag-decoration">release-92cf59d</div><div id="tag21688" onclick="CopyToClipboard('tag21688');return false;" class="tag-decoration">release-9.5.0</div><div id="tag17956" onclick="CopyToClipboard('tag17956');return false;" class="tag-decoration">release-v9</div><div id="tag3747" onclick="CopyToClipboard('tag3747');return false;" class="tag-decoration">release-v9.5</div><div id="tag17092" onclick="CopyToClipboard('tag17092');return false;" class="tag-decoration">release-v9.5.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/92cf59d1ec77524aa0ce1f6a9bf1d444afa331ab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50238313609" target="_blank">2026-12-18 06:13:56</a></td></tr>
<tr><td><div id="tag9472" onclick="CopyToClipboard('tag9472');return false;" class="tag-decoration">testing</div><div id="tag22453" onclick="CopyToClipboard('tag22453');return false;" class="tag-decoration">testing-1ac6b6e</div><div id="tag280" onclick="CopyToClipboard('tag280');return false;" class="tag-decoration">testing-9.6.0</div><div id="tag26445" onclick="CopyToClipboard('tag26445');return false;" class="tag-decoration">testing-v9</div><div id="tag6858" onclick="CopyToClipboard('tag6858');return false;" class="tag-decoration">testing-v9.6</div><div id="tag32583" onclick="CopyToClipboard('tag32583');return false;" class="tag-decoration">testing-v9.6.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/1ac6b6ea90cf044dd780aa3d6491667a403b4d37" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50848201745" target="_blank">2026-12-21 16:37:54</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
