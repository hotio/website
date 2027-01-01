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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23134" onclick="CopyToClipboard('tag23134');return false;" class="tag-decoration">release</div><div id="tag20476" onclick="CopyToClipboard('tag20476');return false;" class="tag-decoration">release-87f96eb</div><div id="tag13692" onclick="CopyToClipboard('tag13692');return false;" class="tag-decoration">release-9.7.0</div><div id="tag18945" onclick="CopyToClipboard('tag18945');return false;" class="tag-decoration">release-v9</div><div id="tag18116" onclick="CopyToClipboard('tag18116');return false;" class="tag-decoration">release-v9.7</div><div id="tag1018" onclick="CopyToClipboard('tag1018');return false;" class="tag-decoration">release-v9.7.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/87f96ebd954af2102dbca8d410ea45ecbdabd729" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52995175994" target="_blank">2026-12-31 15:58:42</a></td></tr>
<tr><td><div id="tag27162" onclick="CopyToClipboard('tag27162');return false;" class="tag-decoration">testing</div><div id="tag12662" onclick="CopyToClipboard('tag12662');return false;" class="tag-decoration">testing-e28cae8</div><div id="tag15738" onclick="CopyToClipboard('tag15738');return false;" class="tag-decoration">testing-9.7.0</div><div id="tag3797" onclick="CopyToClipboard('tag3797');return false;" class="tag-decoration">testing-v9</div><div id="tag11317" onclick="CopyToClipboard('tag11317');return false;" class="tag-decoration">testing-v9.7</div><div id="tag23730" onclick="CopyToClipboard('tag23730');return false;" class="tag-decoration">testing-v9.7.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/e28cae826e202e2592f6458a78f91f67d7674012" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/53127066493" target="_blank">2027-01-01 10:41:31</a></td></tr>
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
