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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14651" onclick="CopyToClipboard('tag14651');return false;" class="tag-decoration">release</div><div id="tag27500" onclick="CopyToClipboard('tag27500');return false;" class="tag-decoration">release-7520244</div><div id="tag21785" onclick="CopyToClipboard('tag21785');return false;" class="tag-decoration">release-9.4.0</div><div id="tag19108" onclick="CopyToClipboard('tag19108');return false;" class="tag-decoration">release-v9</div><div id="tag17173" onclick="CopyToClipboard('tag17173');return false;" class="tag-decoration">release-v9.4</div><div id="tag3114" onclick="CopyToClipboard('tag3114');return false;" class="tag-decoration">release-v9.4.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/7520244d4bd12760589e93759bc4d7caefb4f7ee" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48415791539" target="_blank">2026-12-09 22:02:14</a></td></tr>
<tr><td><div id="tag4081" onclick="CopyToClipboard('tag4081');return false;" class="tag-decoration">testing</div><div id="tag11149" onclick="CopyToClipboard('tag11149');return false;" class="tag-decoration">testing-4396e93</div><div id="tag1153" onclick="CopyToClipboard('tag1153');return false;" class="tag-decoration">testing-9.4.0</div><div id="tag4058" onclick="CopyToClipboard('tag4058');return false;" class="tag-decoration">testing-v9</div><div id="tag13643" onclick="CopyToClipboard('tag13643');return false;" class="tag-decoration">testing-v9.4</div><div id="tag14965" onclick="CopyToClipboard('tag14965');return false;" class="tag-decoration">testing-v9.4.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/4396e9323617e059e0b7925641ec29524713e771" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/48415714174" target="_blank">2026-12-09 22:01:48</a></td></tr>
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
