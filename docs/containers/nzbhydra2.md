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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12373" onclick="CopyToClipboard('tag12373');return false;" class="tag-decoration">release</div><div id="tag7542" onclick="CopyToClipboard('tag7542');return false;" class="tag-decoration">release-68a43e3</div><div id="tag27066" onclick="CopyToClipboard('tag27066');return false;" class="tag-decoration">release-9.7.0</div><div id="tag15222" onclick="CopyToClipboard('tag15222');return false;" class="tag-decoration">release-v9</div><div id="tag19922" onclick="CopyToClipboard('tag19922');return false;" class="tag-decoration">release-v9.7</div><div id="tag30917" onclick="CopyToClipboard('tag30917');return false;" class="tag-decoration">release-v9.7.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/68a43e329f8c41e20875730ea8641d195b1ab109" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/53127055353" target="_blank">2027-01-01 10:41:24</a></td></tr>
<tr><td><div id="tag12111" onclick="CopyToClipboard('tag12111');return false;" class="tag-decoration">testing</div><div id="tag16370" onclick="CopyToClipboard('tag16370');return false;" class="tag-decoration">testing-e28cae8</div><div id="tag20995" onclick="CopyToClipboard('tag20995');return false;" class="tag-decoration">testing-9.7.0</div><div id="tag30108" onclick="CopyToClipboard('tag30108');return false;" class="tag-decoration">testing-v9</div><div id="tag15527" onclick="CopyToClipboard('tag15527');return false;" class="tag-decoration">testing-v9.7</div><div id="tag1008" onclick="CopyToClipboard('tag1008');return false;" class="tag-decoration">testing-v9.7.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/e28cae826e202e2592f6458a78f91f67d7674012" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/53127066493" target="_blank">2027-01-01 10:41:31</a></td></tr>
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
