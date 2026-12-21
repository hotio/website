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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14028" onclick="CopyToClipboard('tag14028');return false;" class="tag-decoration">release</div><div id="tag14211" onclick="CopyToClipboard('tag14211');return false;" class="tag-decoration">release-92cf59d</div><div id="tag15143" onclick="CopyToClipboard('tag15143');return false;" class="tag-decoration">release-9.5.0</div><div id="tag18645" onclick="CopyToClipboard('tag18645');return false;" class="tag-decoration">release-v9</div><div id="tag9657" onclick="CopyToClipboard('tag9657');return false;" class="tag-decoration">release-v9.5</div><div id="tag16098" onclick="CopyToClipboard('tag16098');return false;" class="tag-decoration">release-v9.5.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/92cf59d1ec77524aa0ce1f6a9bf1d444afa331ab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50238313609" target="_blank">2026-12-18 06:13:56</a></td></tr>
<tr><td><div id="tag7874" onclick="CopyToClipboard('tag7874');return false;" class="tag-decoration">testing</div><div id="tag31983" onclick="CopyToClipboard('tag31983');return false;" class="tag-decoration">testing-f2a2116</div><div id="tag5810" onclick="CopyToClipboard('tag5810');return false;" class="tag-decoration">testing-9.5.0</div><div id="tag11168" onclick="CopyToClipboard('tag11168');return false;" class="tag-decoration">testing-v9</div><div id="tag16294" onclick="CopyToClipboard('tag16294');return false;" class="tag-decoration">testing-v9.5</div><div id="tag15566" onclick="CopyToClipboard('tag15566');return false;" class="tag-decoration">testing-v9.5.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/f2a211617dd9b46d4d0bea2a68b908bcc076b70a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50238312736" target="_blank">2026-12-18 06:13:55</a></td></tr>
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
