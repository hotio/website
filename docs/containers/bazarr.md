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
<tr><td><div id="tag8965" onclick="CopyToClipboard('tag8965');return false;" class="tag-decoration">nightly</div><div id="tag12634" onclick="CopyToClipboard('tag12634');return false;" class="tag-decoration">nightly-f1fc50a</div><div id="tag590" onclick="CopyToClipboard('tag590');return false;" class="tag-decoration">nightly-1.6.4-beta.17</div><div id="tag8746" onclick="CopyToClipboard('tag8746');return false;" class="tag-decoration">nightly-v1</div><div id="tag15812" onclick="CopyToClipboard('tag15812');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag18769" onclick="CopyToClipboard('tag18769');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/bazarr/commit/f1fc50a7e4e6e6c8f7d3c4400ea59dfc461aaa97" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/53109798971" target="_blank">2027-01-01 07:56:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23048" onclick="CopyToClipboard('tag23048');return false;" class="tag-decoration">release</div><div id="tag12997" onclick="CopyToClipboard('tag12997');return false;" class="tag-decoration">release-0d38bf6</div><div id="tag10276" onclick="CopyToClipboard('tag10276');return false;" class="tag-decoration">release-1.6.3</div><div id="tag21776" onclick="CopyToClipboard('tag21776');return false;" class="tag-decoration">release-v1</div><div id="tag32184" onclick="CopyToClipboard('tag32184');return false;" class="tag-decoration">release-v1.6</div><div id="tag7540" onclick="CopyToClipboard('tag7540');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/bazarr/commit/0d38bf6b20f57edafe4811e3cbc290ce565a290b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/bazarr/actions/runs/53109796389" target="_blank">2027-01-01 07:56:10</a></td></tr>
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
